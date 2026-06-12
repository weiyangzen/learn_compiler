# Research: sources/llvm-project/clang-tools-extra/clang-tidy/tool/check_update_docs.py

## Purpose
Checks whether clang-tidy check documentation list output is up to date by running `add_new_check.py --update-docs` on a temporary copy of the relevant tree.

## Important APIs/Data Structures
Defines path constants for `EXTRA_DIR`, `CLANG_TIDY_DIR`, `DOCS_DIR`, and `LIST_DOC`. Main helpers are `read_text`, `write_text`, `generate_updated_list`, and `main`.

## Control Flow
`main()` requires `-o/--output`, generates a fresh `list.rst` in a temporary copied `clang-tools-extra` layout, writes the generated content to the requested output path, then compares it against the repository's current `LIST_DOC`. If they differ, it prints a message explaining how to update docs but still returns `0`, leaving diff-based test infrastructure to fail.

## Dependencies
Uses Python standard modules `argparse`, `io`, `os`, `shutil`, `subprocess`, `sys`, `tempfile`, and typing helpers. Depends on the sibling `add_new_check.py` script and the clang-tools-extra docs/clang-tidy directory layout.

## Integration Points
Designed for documentation update checks, likely lit tests that compare `-o` output. It avoids mutating the working tree by operating on a temporary copy.

## Risks
`copytree` of the docs and clang-tidy directories can be expensive. Any side effects or layout assumptions in `add_new_check.py` must work in the copied tree. Subprocess failures propagate via `check=True`.

## Test/Build Signals
The script itself has no listed unit test. Validation comes from running it in the docs test pipeline and checking whether generated `list.rst` matches the committed version.
