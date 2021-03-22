Welcome to the _Practical Considerations for Clinical Natural Language Processing_ wiki!

Our wiki provides a checklist of questions to get you started on your next clinical NLP project.  Also, a list of NLP community resources to get you going that includes software, clinical notes and annotated linguistic corpora for English clinical text.  

If you'd like to become a contributor to our wiki, please contact us!  We'd love to have more people get involved with extending and maintaining this community resource.

***


| TASK | DATA SOURCE | SIZE | CONCEPTS | VOCABULARY | WEBSITE | NOTES |
| ---- | ----------- | ---- | -------- | ---------- | ------- |------ |
| ShARe/CLEF 2013, tasks 1 and 2 | Clinical records (MIMIC II, v2.5) – discharge summaries, ECG reports, echo reports, radiology reports | 300 notes (200 train / 100 test)  | Disorders, acronyms/abbreviations | UMLS | [Linguistic Annotations](http://center.healthnlp.org); [Clinical Text](https://physionet.org/content/semeval2015/2.0/ ) | Limited to ICU type of notes.  Annotations and text are not obtained through the same portal |
| SemEval-2015 task 14 | ShARe corpus - MIMIC II clinical notes | 298 train / 133 dev / 100 test | Disorders attributes: CUI, negation, subject, uncertainty, course, severity, conditional, generic, body location | UMLS | 
| I2b2 – de-identification challenge (2006) | discharge summaries – i2b2/VA | total notes: 889 (669 train / 220 test) | PHI: patients, doctors, hospitals, IDs, dates, locations, phone numbers, ages  |  |  |  [Linguistic Annoations](https://portal.dbmi.hms.harvard.edu/) |
|  i2b2 – smoking challenge (2006) | discharge summaries | total notes: 502 (398 train / 104 test) | Smoking status: Past smoker, current smoker, smoker, non-smoker, unknown  |  |  |  [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/) |
|  i2b2 – obesity and comorbidity challenge (2008) | discharge summaries – Partners HealthCare Research Patient Data Repository | Notes: 1,237 (730 train / 507 test) | Obesity and comorbidities: present, absent, questionable, unmentioned |  |  | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/) |
| i2b2 – Medication challenge (2009) | discharge summaries – Partners HealthCare | notes: 1,243 (696 train / 547 test) | Medication, dosage, mode, frequency, duration, reason  |  |  | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/) |
| I2b2 – Concepts, assertions, relations (2010)| discharge summaries – Partners HealthCare, i2b2/VA, U Pittsburgh | 1,748 (394 train / 477 test / 877 unannotated) | clinical concepts extraction | | | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/)|
| i2b2 – Concepts, assertions, relations (2010) | discharge summaries – Partners HealthCare, i2b2/VA, U Pittsburgh | 1,748 (394 train / 477 test / 877 unannotated) | Assertion status: Present, absent, possible, conditional, hypothetical, not associated with the patient | | | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/)|
| i2b2 – Concepts, assertions, relations (2010) | discharge summaries – Partners HealthCare, i2b2/VA, U Pittsburgh | 1,748 (394 train / 477 test / 877 unannotated) | Relations: medical problem - treatment relations / medical problem - test relations / medical problem - medical problem relations | | | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/)|
| i2b2 – Coreference challenge (2011) Clinical Partners HealthCare, i2b2/VA, Beth Israel | discharge summaries, progress notes, clinical reports, pathology reports, radiology reports, surgical pathology reports | 5907 | coreference resolution  | | | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/)|
| i2b2 – sentiment analysis (2011) | suicide notes | 1000  | | | | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/)|
| I2b2 – temporal relations task (2012), SemEval 2016 – Clinical TempEval Tasks | discharge summaries – Partners HealthCare, i2b2/VA, U Pittsburgh | 394 | | | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/)|
| i2b2 – Deidentification (2014) | clinical notes | 296 patients, 1304 notes | | | | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/)|
| i2b2 – heart disease risk factors (2014) | clinical notes | Longitudinal record for 296 patients, 1304 notes, 3 cohorts: with CAD, no CAD, develop CAD | Risk factors: diabetes, CAD, Hyperlipidemia, Hypertension, Obesity, Family History, Smoker, Medication | | | [Linguistic Annotations](https://portal.dbmi.hms.harvard.edu/)|
| IRDoC for Psychiatry Challenge* - 2016 CEGS N-GRID shared tasks | neuropsychiatry clinical records – Partners HealthCare, Neuropsychiatric Genome_Scale and RDoC individualized Domains, Harvard Medical School | 816  | | | |
| THYME – temporal relations, Clinical TempEval 2015, 2016, 2017 | Pathology, radiology, oncology notes for colon and breast cancer patients | 1200 | | | | [Health NLP Consortium](http://center.healthnlp.org) |
| MiPACQ (Multi-source integrated Platform for Answering Clinical Questions) | Clinical Notes from the Mayo Clinic | 500 | Part-of-speech tags, syntactic trees, predicate-argument structure | UMLS | | [Health NLP Consortium](http://center.healthnlp.org) |
| DeepPhe | | radiology, pathology, oncology notes of breast cancer patients from the UPMC | 130 | entities, coreference, temporal expressions, temporal relations, cancer specific attributes (stage, grade, TNM, receptors, metastasis)| | [Health NLP Consortium](http://center.healthnlp.org) |
| CLEF | Suicide Notes Database | 1300 notes collected between 1950 and 2011, 1,278 annotated notes | | | | [Health NLP Consortium](http://center.healthnlp.org) |
| Clinical Abbreviation Sense Inventory |  | 352,267 dictated clinical notes, 440 most frequently used abbreviations and acronyms | medical abbreviations | UMLS, ADAM, Stedman’s Medical Abbreviations, Acronyms & Symbols (4th edition) | | [Linguistic Annotations](https://conservancy.umn.edu/handle/11299/137703)|
| BioScope | | clinical records, abstracts and full articles | 20,000 sentences | Negation, speculation and linguistic scope | | [Linguistic Annotations](https://rgai.inf.u-szeged.hu/node/105) |
| CRAFT | Biomedical literature | 97 full length papers (>790,000 terms) | All mentions of biomedical concepts from 9 ontologies / coreference / Penn Treebank markup | Cell type ontology, the Chemical Entities of Biological Interest ontology, the NCBI Taxonomy, the Protein Ontology, the Sequence Ontology, the entries in Entrez Gene database, 3 subontologies of the Gene Ontology | | [Linguistic Annotations](http://bionlp-corpora.sourceforge.net/CRAFT/)| 
| GENIA event extraction | Biomedical literature | PubMed abstracts and PMC full papers | Events occurring upon gene or gene product:
Gene expression, Transcription, Protein catabolism, Phosphorylation, Localization, Binding, Regulation, Positive regulation, Negative regulation | | [Linguistic Annotations](http://2011.bionlp-st.org/home/genia-event-extraction-genia)|
| BioInfer | Biomedical literature | Biomedical abstracts, 1,100 sentences | Entities, relationships and syntactic dependencies
Protein, gene and relationships | | [Linguistic Annotations](http://mars.cs.utu.fi/BioInfer/)|
| NCBI disease corpus | Biomedical | 793 PubMed abstracts | 6,892 disease mentions, 790 unique disease concepts | Disease MeSH, OMIM | 
https://www.ncbi.nlm.nih.gov/CBBresearch/Dogan/DISEASE/ |
| BioCreative V | Biomedical | 1,500 PubMed articles, 500 train/test/val | Chemicals, diseases and relations MeSH |  | | https://biocreative.bioinformatics.udel.edu/accounts/login/?next=/resources/corpora/biocreative-v-cdr-corpus/|



 


 
 
 




