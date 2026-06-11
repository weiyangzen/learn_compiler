# Research: sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/clang.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/lib/libscanbuild/clang.py`
Thin wrapper around `clang` subprocess behavior: version probing, frontend argument expansion via `-###`, checker discovery, CTU capability tests, and target triple extraction. Key symbols are `get_arguments`, `get_checkers`, `get_active_checkers`, `parse_checkers`, `is_ctu_capable`, `get_triple_arch`, and `ClangErrorException`. It depends on `run_command` and shell decoding logic because `clang -###` prints a shell-escaped frontend invocation. Integration role: `analyze.py` uses it to construct real analyzer invocations and CTU arch directories; argument parsing uses it for `--help-checkers` and CTU validation. Risks: parsing assumes the last `-###` output line is the frontend command and uses regexes over human-readable text; checker parsing is format-sensitive to `clang -analyzer-checker-help`. Study notes: active-checker detection works by extracting `-analyzer-checker=` flags from expanded analyzer commands across four language modes.
