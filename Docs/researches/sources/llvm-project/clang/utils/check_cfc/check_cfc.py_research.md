# Research: sources/llvm-project/clang/utils/check_cfc/check_cfc.py

Source group: `group-006137-b3ecbf45afc8`
Grouped report: `Docs/researches/groups/group-006137-b3ecbf45afc8_research.md`

## `sources/llvm-project/clang/utils/check_cfc/check_cfc.py`
Compiler-wrapper script that runs a normal compile, then alternate compiles to verify codegen stability under selected transformations. Key symbols are argument/file helpers, `WrapperCheck` plus concrete checks (`dash_g_no_change`, `dash_s_no_change`), and environment rewriting to avoid recursively calling the wrapper; dependencies include `obj_diff`, `objdump`, configparser, temp files, and the compiler itself. Main risks are Python 2/3 compatibility seams (`imp`, `readfp`, bytes/text handling), platform-specific shell behavior, and the wrapper’s destructive choice to delete the original output on check failure.
