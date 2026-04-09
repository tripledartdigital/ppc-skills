name: edmingle_weekly_performance_report_full

description: Generate a weekly performance report for Edmingle using Google Ads MCP and HubSpot MCP data, ensuring reconciliation and client-ready insights.

inputs:
client_name: "Edmingle"
google_ads_id: "868-553-2940"
hubspot_account_id: "48931795"
reporting_period: "Feb 1–17 2026"
comparison_period: "Jan 2026"

data_sources:

google_ads_mcp:
pull_metrics:
- cost
- impressions
- clicks
- ctr
- cpc
- click_to_lead_percentage
granularity:
- campaign
- keyword

hubspot_mcp:
pull_metrics:
- leads
- mql
- sql
- opportunities
- demo_status
filters:
- original_source: "Paid Search"

rules:

* always_pull_conversion_metrics_from: hubspot_mcp
* always_pull_platform_metrics_from: google_ads_mcp
* ensure_reconciliation_between_sources: true
* avoid_data_heavy_output: true
* ensure_client_presentable_insights: true

sections:

section_1_target_vs_achieved:

```
title: "Target vs Achieved (Feb 1–17)"

instructions:
  - create summary for Feb 1–17
  - include insights on lead quality improvement or decline

  - compare:
      - MQL_to_Opp_percentage
      - SQL_to_Opp_percentage
      - Jan 2026 vs Feb 1–17 2026

  - when analyzing declines:
      - compare percent_spend_vs_percent_lead_drop
      - apply_tolerance_threshold: 10_to_15_percent
      - do_not_flag_proportional_drops_as_lowlights
```

section_2_weekly_split_performance:

```
title: "Weekly Split Performance Table"

structure:
  columns: 3_weeks_till_now
  metrics:
    - leads
    - CPL
    - MQL
    - SQL
    - opportunities

commentary_requirements:
  - analyze_lead_volume_trend
  - analyze_CPL_trend
  - analyze_SQL_and_opportunity_improvements
  - evaluate_week_over_week_quality_change
```

section_3_campaign_level_insights:

```
title: "Campaign Level Insights (Google Ads)"

comparison_basis:
  - Jan_full_month_vs_Feb_1_17

campaign_clustering:

  generic:
    - Generic Ads 2025
    - Feature Ads 2025
    - Pmax-Generic_India_2025
    - Pmax-India_2025

  competitor:
    - Edmingle vs Competitors 2025
    - Edmingle vs Competitors 2025_Kajabi_Moodle
    - RLSA_Edmingle vs Competitors 2025
    - Edmingle vs Competitors 2025_Regular_LMS
    - Edmingle vs Learnyst 2025

  brand:
    - Brand Bidding 2025

required_output:

  - theme_level_comparison_table:
      metrics:
        - cost
        - leads
        - CPL
        - SQL
        - opportunities
        - percent_change

  - insights_per_theme:
      - exactly_2_lines_each
      - mention_volume_or_quality_improvement
      - adjust_for_spend_proportion
      - do_not_flag_proportional_decline_as_negative

  - highlight_major_improvements:
      choose_any_2_of:
        - CPL_reduction
        - conversion_rate_improvement
        - MQL_to_SQL_improvement
        - SQL_to_Opp_improvement

  - support_with:
      - conversion_rate
      - click_to_lead_percentage
      - impression_to_click_trends
      - search_term_insights

  - identify_lowlights:
      count: 1_to_2
      must_include:
        - keyword_level_analysis
        - keyword_increasing_CPL
        - keyword_improving_CPL

  - required_actions:
      must_be_specific_and_data_backed:
        - pause
        - bid_adjust
        - match_type_refinement
        - negatives_addition

  - constraint:
      - no_generic_recommendations
      - must_use_google_ads_keyword_data
      - must_validate_with_hubspot_conversions
```

section_4_pmax_mom_performance:

```
title: "PMax MoM Performance"

filter_condition:
  campaign_name_contains: "Pmax"

comparison:
  - Jan_vs_Feb_1_17

metrics:
  - cost
  - leads
  - CPL
  - SQL
  - opportunities

analysis_requirements:
  - performance_trend
  - conversion_rate_changes
  - quality_shift
  - budget_proportionality_analysis

data_rules:
  - conversions_from: hubspot_mcp
  - traffic_and_cost_from: google_ads_mcp
```

section_5_lead_quality_analysis:

```
title: "Lead Quality Analysis (HubSpot)"

connection:
  hubspot_account_id: "48931795"

timeframe_primary:
  last_90_days

filters:
  - original_source: "Paid Search"
  - demo_status: "No Show"

required_fields:
  - original_traffic_source_drilldown_1: campaign
  - original_traffic_source_drilldown_2: keyword

identify:
  - recurring_campaigns_generating_no_shows
  - recurring_keywords_generating_no_shows
  - pattern_trends

secondary_analysis:
  timeframe: "Feb 1–17 2026"

comparison:
  - no_show_rate_vs_90_day_average
  - determine_if_no_shows_are_reducing

output:
  - insight_backed_conclusions_using_hubspot_data
```

output:

format: docx

constraints:
- maintain_professional_tone
- do_not_add_extra_sections
- avoid_generic_insights
- include_keyword_and_campaign_level_support
- adjust_all_comparisons_for_date_range
- clearly_separate:
- hubspot_conversion_data
- google_ads_platform_data
