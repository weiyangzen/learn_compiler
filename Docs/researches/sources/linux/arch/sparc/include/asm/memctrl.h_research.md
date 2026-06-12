# Research: sources/linux/arch/sparc/include/asm/memctrl.h

## Purpose
Declares a callback registration interface for translating memory-controller syndrome/address information into DIMM-identifying text.

## Important APIs/Data Structures
- `typedef dimm_printer_t`.
- Registration functions `register_dimm_printer()` and `unregister_dimm_printer()`.

## Control Flow
Platform-specific memory-controller code registers a formatter callback. Error-reporting paths can then call into the registered printer to turn syndrome code and physical address into human-readable DIMM information.

## Dependencies
- No direct includes; relies on common C types in consuming translation units.

## Integration Points
ECC/parity error reporting and PROM-assisted physical-memory identification use this hook.

## Risks
This is a global callback interface, so registration ordering and duplicate providers matter. A missing or buggy printer degrades diagnosability rather than core function.

## Test/Build Signals
Build signal is successful memory-controller and error-reporting compilation. Runtime signal is enriched hardware error logs naming affected DIMMs.
