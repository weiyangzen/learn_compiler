# Research: sources/llvm-project/clang/test/Driver/XRay/xray-instrument.c

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/XRay/xray-instrument.c`
Purpose: tests `-fxray-instrument` support matrix across targets and host/device offloading cases. Important configuration includes supported FreeBSD/macOS targets, rejection on Windows and HIP device compilation, and acceptance with `-Xarch_host`. Risk/study: ensures host-only application of XRay flags in offload builds.
