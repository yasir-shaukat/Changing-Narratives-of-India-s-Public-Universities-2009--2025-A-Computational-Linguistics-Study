# Computational Grounded Theory for News Framing: Longitudinal Framing of India’s Public Universities in News Media (2009-2025)

This repository contains the code and analysis pipeline for our longitudinal study of how English-language news outlets frame major national public universities in India.

Following a Computational Grounded Theory approach, the workflow uses a ten-step mixed-methods pipeline combining multi-label institutional classification, unsupervised Latent Dirichlet Allocation (LDA) topic modeling, and VADER sentiment analysis.

## Key Findings at a Glance
- **Jawaharlal Nehru University (JNU):** Coverage centers overwhelmingly on political dissent, student activism, and ideological conflict (82.45% of articles).
- **Jamia Millia Islamia & Aligarh Muslim University (AMU):** Framing shifts sharply toward minority identity, policing, and security during flashpoints such as the 2019–2020 Citizenship Amendment Act (CAA) protests.
- **IITs & IIMs:** Maintain steady, favorable narratives tied to academic rigor, entrance exams, and employability.

## Corpus Overview
- **Timeframe:** April 3, 2009 – December 31, 2025
- **Size:** 7,496 wide corpus records covering 6,716 unique articles across 60 English-language news outlets (no missing titles, dates, sources, or body texts)
- **Sources:** LexisNexis/Nexis Uni, MediaCloud, GDELT, and public web archives

For longitudinal modeling, the corpus is split into three empirical phases:
| Phase | Period | Records ($N$) | Focus |
| :--- | :--- | :---: | :--- |
| **Phase I** | 2008–2017 | 1,809 | Baseline campus-politics visibility |
| **Phase II** | 2018–2020 | 2,705 | Peak protest mobilization and policing |
| **Phase III** | 2021–2025 | 2,655 | Post-protest stabilization and NEP 2020 rollout |

*Note on data sharing:* Because much of the corpus comes from licensed news archives (including LexisNexis/Nexis Uni), raw full-text CSVs are not included in this repository. Only the analysis code, pipeline structure, and reproduction notes are hosted here.

## Repository Structure
```text
.
├── notebooks/
│   └── analysis_pipeline.ipynb   # Main 10-step pipeline (outputs cleared for size)
├── requirements.txt              # Optional: Python dependencies
└── README.md
```

*Note:* Cell outputs were cleared from `analysis_pipeline.ipynb` before uploading to stay under GitHub's 25 MB file-size limit. Running the notebook top-to-bottom regenerates the tables and figures once your input dataset is pointed to in the setup cells.

## Setup & Usage
The pipeline was built and run in **Google Colab**.

1. Open `notebooks/analysis_pipeline.ipynb` in Google Colab (or locally in Jupyter).
2. Install the required packages if running outside Colab (`pandas`, `numpy`, `scikit-learn`, `gensim`, `nltk`, `vaderSentiment`, `matplotlib`, `seaborn`).
3. Configure any API keys or local data paths using environment variables or Colab Secrets rather than hardcoding credentials.
4. Run the cells sequentially.

## Limitations to Keep in Mind
- **Archive expansion & outlet skew:** Article counts climb steeply after 2016 partly due to broader digital archiving, not solely event frequency. The top 10 outlets supply 76.36% of the corpus.
- **Model constraints:** Bag-of-words LDA drops word order and irony, so held-out perplexity (1,695.17) should be read alongside our 79.5% human validation rate ($n=200$).
- **Sentiment scores:** Negative VADER polarity during protests picks up conflict-oriented vocabulary rather than direct editorial hostility.
- **Language scope:** Restricting the dataset to English-language reporting captures elite discourse and leaves out larger vernacular readerships.

## Citation
If you use or adapt this workflow, please cite the paper:

```bibtex
@misc{[authorYEARkeyword],
  title  = {[Paper Title]},
  author = {[Author Name(s)]},
  year   = {2026},
  url    = {[https://github.com/yasir-shaukat/Changing-Narratives-of-India-s-Public-Universities-2009--2025-A-Computational-Linguistics-Study]}
}
```
