# Research: sources/llvm-project/lld/test/COFF/Inputs/order.yaml

## Purpose
COFF object with three COMDAT `.text` sections named by symbols `unrelated2`, `fn4`, and `fn1`. It supports tests for function ordering and COMDAT layout.

## Important APIs/Data Structures
Uses AMD64 COFF, three `.text` sections with `IMAGE_SCN_LNK_COMDAT`, section-definition symbols, and external function symbols tied to distinct section numbers.

## Control Flow
lld treats each function as a separate COMDAT contribution and can reorder or retain them according to `/order`, profile, or symbol-order directives in the parent test.

## Dependencies
Depends on COFF COMDAT handling and lld's ordered section placement logic.

## Integration Points
Used by order/map tests that need multiple independently placeable functions with known symbol names.

## Risks
Section number associations are essential; moving symbols between sections changes the order fixture. Identical byte contents can interact with ICF if enabled by the parent test.

## Test/Build Signals
Expected signals are deterministic placement of `fn1`, `fn4`, and `unrelated2` in map/readobj output according to the requested order.

