# Research: sources/linux/drivers/net/phy/stubs.c

## Purpose
This file defines and exports the global `phylib_stubs` pointer. It is a minimal linkage point for optional phylib stub operations supplied elsewhere.

## Important APIs and data structures
The only symbol is `const struct phylib_stubs *phylib_stubs`, exported with `EXPORT_SYMBOL_GPL()`.

## Control flow
There is no runtime control flow in this file. It only provides storage for a global pointer and makes it available to GPL modules.

## Dependencies
The file includes `phylib.h`, which declares `struct phylib_stubs`, and uses the kernel GPL export macro.

## Integration points
Other phylib code or modules can reference the exported `phylib_stubs` pointer when optional stub behavior is installed or queried.

## Risks
The file itself has little behavioral risk, but global mutable pointer use depends on external code coordinating initialization and lifetime safely.

## Test and build signals
Build signals are successful compilation and symbol export. Runtime signals are indirect: users of `phylib_stubs` must see either a valid provider-installed pointer or NULL and handle both cases.
