# Research: sources/linux/drivers/regulator/slg51000-regulator.h

## Purpose
This header defines the SLG51000 register map and bit masks used by `slg51000-regulator.c`. It is the local hardware contract for system-control, GPIO, LUT, mux, power-sequence, LDO, OTP, and lock registers.

## Important APIs and Data Structures
There are no functions or C data structures in this header. Its important API surface is the set of `#define` constants, including register addresses such as `SLG51000_LDO1_VSEL`, event/status/mask register addresses for every LDO, and bit masks such as `SLG51000_VSEL_MASK`, `SLG51000_SEL_VRANGE_MASK`, `SLG51000_SEL_BYP_MODE_MASK`, `SLG51000_EVT_ILIM_FLAG_MASK`, and `SLG51000_IRQ_HIGH_TEMP_WARN_MASK`.

## Control Flow
The header does not implement control flow directly. Its constants drive the C file's regmap access tables, dynamic descriptor initialization, voltage range decisions, bypass-mode detection, IRQ event decoding, and fault-log messages.

## Dependencies
The header is self-contained apart from normal C preprocessing and include guards. It assumes users include Linux bit helpers separately when they need `BIT()` or similar macros; this file mostly defines explicit shifted masks.

## Integration Points
`slg51000-regulator.c` includes this file and uses the constants for every hardware register access. Any device-tree or regulator-core integration is indirect through the C driver that consumes these definitions.

## Risks
The register names and comments are the only documentation available to the driver; an address or mask error directly changes hardware access. Some comments mention broad register ranges, so future edits need care not to infer that every register in a range is safe to write. The header duplicates many similarly patterned LDO definitions, making copy/paste mistakes a likely maintenance risk.

## Test and Build Signals
Build validation is mainly that the C driver compiles and all referenced macros exist. Runtime validation is indirect: successful register access, correct voltage selector behavior, bypass-mode detection, and IRQ decoding all confirm that this header's addresses and masks match the SLG51000 hardware.
