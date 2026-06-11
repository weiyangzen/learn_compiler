# Research: sources/llvm-project/clang/test/Driver/XRay/xray-shared.cpp

Source group: `group-005803-e46718fd265c`
Grouped report: `Docs/researches/groups/group-005803-e46718fd265c_research.md`

## `sources/llvm-project/clang/test/Driver/XRay/xray-shared.cpp`
Purpose: validates `-fxray-shared` support only on selected PIC-capable targets. Important cases are target allow/deny list, required `-fPIC`, and Darwin’s implicit PIC on 64-bit. Risk/study: combination-policy test, not runtime functionality.
