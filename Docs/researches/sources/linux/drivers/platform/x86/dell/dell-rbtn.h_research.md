# Research: sources/linux/drivers/platform/x86/dell/dell-rbtn.h

## Purpose
`dell-rbtn.h` is the small private/public header for Dell radio-button notifier integration. It lets consumers register for events from `dell-rbtn.c`.

## Important APIs/Data Structures
The header forward-declares `struct notifier_block` and declares `dell_rbtn_notifier_register()` and `dell_rbtn_notifier_unregister()`.

## Control Flow
There is no runtime control flow in the header. Implementations in `dell-rbtn.c` register or unregister consumers on an atomic notifier chain and optionally toggle the driver’s own rfkill devices.

## Dependencies
It intentionally avoids including notifier headers by using a forward declaration, keeping consumers lightweight.

## Integration Points
`dell-laptop.c` includes this header but dynamically resolves the symbols with `symbol_request()` so it can cooperate with `dell-rbtn` when available.

## Risks
The declarations expose functions that may not be present at runtime when built as modules, so consumers must handle missing symbols. Static built-in ordering is handled outside this header by late init in `dell-laptop.c`.

## Test/Build Signals
Compile consumers with and without `CONFIG_DELL_RBTN`. Runtime signal is successful notifier registration on systems with slider-type `dell-rbtn` devices.
