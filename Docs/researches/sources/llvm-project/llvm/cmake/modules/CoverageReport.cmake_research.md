# Research: sources/llvm-project/llvm/cmake/modules/CoverageReport.cmake

Source group: `group-006142-efdf5d849610`
Grouped report: `Docs/researches/groups/group-006142-efdf5d849610_research.md`

## `sources/llvm-project/llvm/cmake/modules/CoverageReport.cmake`
- Purpose: adds coverage-report utility targets when LLVM is built with coverage instrumentation.
- Important symbols/configuration: gated by `LLVM_BUILD_INSTRUMENTED_COVERAGE`; finds `llvm-cov` and `llvm-profdata`; defines cache vars `LLVM_CODE_COVERAGE_TARGETS`, `LLVM_COVERAGE_SOURCE_DIRS`; custom targets `clear-profile-data` and `generate-coverage-report`.
- Dependencies/integration: uses `prepare-code-coverage-artifact.py`, target property `TYPE`, global property `LLVM_EXPORTS`, profile dir vars like `LLVM_PROFILE_DATA_DIR`; `generate-coverage-report` depends on `check-llvm`.
- Risks/study notes: target selection defaults to exported LLVM targets but only keeps shared libraries/executables. If `LLVM_CODE_COVERAGE_TARGETS` is explicitly set, the loop still appends `${COV_TARGETS}`, so behavior depends on whether `COV_TARGETS` is empty from earlier logic.
