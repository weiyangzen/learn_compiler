# Research: sources/llvm-project/clang/include/clang/Basic/Target/MSP430/gen-msp430-def.py

Source group: `group-004793-913962f75d3c`
Grouped report: `Docs/researches/groups/group-004793-913962f75d3c_research.md`

## `sources/llvm-project/clang/include/clang/Basic/Target/MSP430/gen-msp430-def.py`
- Purpose: generator script that converts TI `devices.csv` into `MSP430Target.def`, classifying MCUs by multiplier support (`software`, `16bit`, `32bit`) and emitting macro-based definitions plus a generic fallback MCU.
- Dependencies/integration/risk: depends only on Python `csv`/`sys`; integration is build-time target database generation, not runtime compiler logic. Risks are brittle CSV-format assumptions (`# Device Name`, `MPY_TYPE`, fixed column indexes, assert-on-unknown multiplier) and lack of graceful recovery if TI changes the upstream file format.
