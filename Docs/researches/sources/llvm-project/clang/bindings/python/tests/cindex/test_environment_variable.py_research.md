# Research: sources/llvm-project/clang/bindings/python/tests/cindex/test_environment_variable.py

Source group: `group-004759-36a8b289af76`
Grouped report: `Docs/researches/groups/group-004759-36a8b289af76_research.md`

## `sources/llvm-project/clang/bindings/python/tests/cindex/test_environment_variable.py`
Purpose: verifies that `LIBCLANG_LIBRARY_FILE` and `LIBCLANG_LIBRARY_PATH` environment variables influence `Config` loading correctly, including failure paths. Important symbols are `reset_import_and_get_fresh_config()`, `unittest.mock.patch.dict`, and `Config.lib`. Integration role: tests module-level configuration state and import-time environment capture. Risks/study notes: it must purge `sys.modules` to reset class state, highlighting that `Config` is globally stateful.
