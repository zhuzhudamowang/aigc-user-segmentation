# Who shares, and who pays?

**Audience segmentation for a generative AI platform**  
Kuangyan Zhu · Undergraduate research · 2026

[Read the one-page insights brief (PDF)](./Audience-Insights.pdf)

A team launching a paid creative tool might start with the people who share the most. My research suggests a reason to pause. One group explored new features and shared content regularly, yet many in that group still used only free features. A quieter group relied on the product for work and paid more consistently.

**My recommendation** is to test a campaign with explorers who have never paid. Show them how to finish a specific task with a ready-to-use prompt. Measure first purchases separately from likes and shares.

## Four audiences, four ways to communicate

The middle column summarizes the thesis findings. The final column gives examples of messages I would test.

| Audience | Behavior observed | Example message |
| --- | --- | --- |
| Power users | Frequent sessions, advanced features and sustained spending | “Bring repeat tasks into one shared team workflow.” |
| Productivity creators | Regular use of core tools across devices, with less community activity | “Pick up your draft on another device.” |
| Social explorers | Frequent sharing and experimentation, with uneven spending | “Turn one photo into three social posts with this prompt.” |
| Infrequent visitors | Short, occasional sessions and very little spending | “Try your first image in one step.” |

## How I reached the recommendation

I cleaned about 80,500 activity records and retained roughly 78,000. I used Python, pandas and scikit-learn to prepare 24 numerical features, including usage frequency, historical spending, feature adoption and sharing. I compared the segments with radar charts and box plots.

### Choosing a segmentation method

| Measure | Canopy K-means | PCA-weighted K-means |
| --- | ---: | ---: |
| Separation on the original data (silhouette score) | **0.3201** | 0.1871 |
| Stability under added noise (adjusted Rand index) | 0.4945 | **0.6133** |

Canopy produced more distinct groups on the original data. I prioritized stability because errors in usage and spending records could change who receives a campaign. Across 30 trials, I added noise to those two fields for 10% of the sample. The PCA-weighted model kept group assignments more consistent under that specific test. Segment boundaries still overlap, so I would validate them on new data before targeting customers.

## What I would test next

My thesis simulated an offer combining a first-month discount and prompt templates. The simulation assumed a treatment effect, so it cannot establish a real increase in revenue.

For a live test, I would randomly assign eligible nonpaying explorers to four groups receiving the usual message, a prompt template, a discount, or both. I would compare the share of users making a first purchase within 30 days and track revenue per eligible user after discounts. I would also review a sample of public replies to see whether people mention price, prompt writing or another barrier.

## Scope and limitations

This case study summarizes my 2026 undergraduate thesis on generative AI user segmentation, particularly Chapters 3–7. The research used activity data and 500 survey responses. Most users did not answer the survey, so inferred preferences are less certain than recorded behavior. Before using the segments commercially, I would repeat the analysis using behavioral data alone.

The figures above are reported thesis results. This portfolio contains an analytical summary and a presentation brief. It excludes individual records, survey responses and the original thesis document.
