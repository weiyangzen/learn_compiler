# Research: sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_create_cdb.py

Source group: `group-006103-8b82071a654b`
Grouped report: `Docs/researches/groups/group-006103-8b82071a654b_research.md`

## `sources/llvm-project/clang/tools/scan-build-py/tests/functional/cases/test_create_cdb.py`
Functional coverage for `intercept-build` compilation database creation, exit codes, append/overwrite behavior, and command normalization. It drives real builds through fixture Makefiles and inspects emitted JSON counts/commands. Integration role is end-to-end validation of `intercept.capture`, wrapper-vs-preload mode, and `split_command` filtering. Risks: several tests are platform/CI conditional (`TRAVIS`) and assume exact entry counts, so compiler/build-system variation can cause brittleness.
