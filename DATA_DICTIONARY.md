# Data dictionary: survey_clean_N120_no_open_text.csv

Columns not described individually are item-level responses whose names follow the questionnaire sections (a = background, b = use, c = Section C scale items, d = Section D competence items, e = assessment and ownership items); `_legend` columns flag cells that contained the response label instead of a value (coded missing).

| Column | Description |
|---|---|
| `rid` | Anonymous respondent code (R1–R120), as used for excerpts in the manuscript |
| `timestamp` | Form submission timestamp (native, sub-second) |
| `wave` | Collection wave (W1, W2, W3) |
| `gap_prev_s` |  |
| `programme` |  |
| `year` |  |
| `year_cat` |  |
| `prior_exp` |  |
| `proficiency` |  |
| `n_languages` |  |
| `current_use` |  |
| `frequency` | Frequency of GenAI use (1 = occasionally … 5 = several times a day) |
| `duration` |  |
| `copy_uncomprehended` | Copying AI-generated code without fully understanding it (1 = never … 5 = always) |
| `independent_first` | Attempting a problem independently before consulting AI (1 = never … 5 = always) |
| `tool_ChatGPT` |  |
| `tool_GitHub Copilot` |  |
| `tool_Google Gemini` |  |
| `tool_Claude` |  |
| `tool_Microsoft Copilot` |  |
| `tool_Cursor` |  |
| `tool_DeepSeek` |  |
| `tool_Other` |  |
| `n_tools` |  |
| `flag_tools_contradiction` |  |
| `act_Understanding programming concepts` |  |
| `act_Generating code` |  |
| `act_Debugging and fixing errors` |  |
| `act_Explaining existing code` |  |
| `act_Writing programming assignments` |  |
| `act_Completing projects` |  |
| `act_Learning new programming languages` |  |
| `act_Understanding algorithms and data structures` |  |
| `act_Preparing for examinations` |  |
| `act_Other` |  |
| `n_activities` |  |
| `c13_explain_helps` |  |
| `c14_write_better` |  |
| `c15_fix_ai_errors` |  |
| `c16_explain_ai_logic` |  |
| `c17_unfamiliar_better` |  |
| `c18_less_confident` |  |
| `c19_depend_instead` |  |
| `c20_less_independent_study` |  |
| `c21_modify_ai_code` |  |
| `d22_develop_alone_legend` |  |
| `d22_develop_alone` |  |
| `d23_decompose_legend` |  |
| `d23_decompose` |  |
| `d24_find_logic_errors_legend` |  |
| `d24_find_logic_errors` |  |
| `d25_justify_decisions_legend` |  |
| `d25_justify_decisions` |  |
| `d26_detect_wrong_ai_legend` |  |
| `d26_detect_wrong_ai` |  |
| `d27_attempt_first_legend` |  |
| `d27_attempt_first` |  |
| `d28_exam_without_ai_legend` |  |
| `d28_exam_without_ai` |  |
| `n_legend_artifacts` |  |
| `used_for_assignment` |  |
| `use_To understand the assignment requirements` |  |
| `use_To generate an initial solution` |  |
| `use_To debug or correct my own code` |  |
| `use_To improve or optimise my code` |  |
| `use_To explain concepts I did not understand` |  |
| `use_To generate most or all of the submitted solution` |  |
| `use_Other` |  |
| `use_I have not used AI for programming assignments` |  |
| `outsourced_solution` |  |
| `generative_use` |  |
| `defend_confidence` |  |
| `defend_confidence_raw` |  |
| `unexplainable_submission` | Frequency of submitting AI-generated code the student could not fully explain (1 = never … 5 = very often) |
| `assign_valid` |  |
| `assign_valid_raw` |  |
| `meth_Individual practical coding examinations` |  |
| `meth_Live coding exercises` |  |
| `meth_Oral code explanation or defence` |  |
| `meth_Debugging unfamiliar code` |  |
| `meth_Individual programming projects` |  |
| `meth_Closed-book examinations` |  |
| `meth_AI-assisted programming projects with documented AI usage` |  |
| `meth_Pair programming` |  |
| `n_methods` |  |
| `impact_raw` |  |
| `impact` |  |
| `policy` |  |
| `concern` |  |
| `completion_flag` |  |
| `PLB` | Perceived learning benefit (mean of 3 items) |
| `AOC` | AI-output oversight capacity (mean of 3 items) |
| `PAD` | Perceived AI dependence (mean of 3 items) |
| `IPC` | Independent programming competence without AI (mean of >= 4 of 7 valid items) |

Course files (`canvas_3126_wide.csv`, `canvas_2775_wide.csv`, `canvas_3130_wide.csv`) contain one row per pseudonymized student (`student_code`) and one column per assessment or format, as percentages of points possible; non-submissions are blank. `canvas_longitudinal.csv` links pseudonymized students across courses 2775 and 3130.