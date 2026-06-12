# Research: sources/linux/arch/m68k/mac/baboon.c

## Purpose
This file manages the Baboon custom IC used on the PowerBook 190, mainly to surface its multiplexed interrupt sources into the m68k Macintosh IRQ framework.

## Important APIs/Data Structures
Important globals are `baboon_present` and the mapped `volatile struct baboon *baboon`. Exported routines are `baboon_init()`, `baboon_register_interrupts()`, `baboon_irq_enable()`, and `baboon_irq_disable()`. The private chained handler `baboon_irq()` reads `mb_ifr` and dispatches child IRQs beginning at `IRQ_BABOON_0`.

## Control Flow
`baboon_init()` is model-gated: only `MAC_MODEL_PB190` gets the fixed `BABOON_BASE` mapping and a present flag. `baboon_register_interrupts()` attaches `baboon_irq()` as the chained handler for `IRQ_NUBUS_C`, reflecting the hardware fact that Baboon is hidden behind NuBus slot C. On an interrupt, `baboon_irq()` masks to the low three status bits, walks each asserted bit, and forwards it through `generic_handle_irq()`. Enable and disable calls delegate to the parent slot interrupt because individual Baboon masking is not understood.

## Dependencies
Dependencies are the Macintosh model table via `macintosh_config`, Baboon register definitions in `<asm/mac_baboon.h>`, IRQ numbering from `<asm/macints.h>`, and the higher-level `mac_irq_enable()` / `mac_irq_disable()` routines.

## Integration Points
This file plugs into `config.c` for detection, `macints.c` for chained registration, and the IDE path indirectly because `config.c` assigns `IRQ_BABOON_1` to Baboon-backed PATA resources. It is also part of the triple-dispatch interrupt path described in `macints.c` for PB190 hardware.

## Risks
The comment explicitly states that per-source masking is unknown, so the implementation falls back to masking the parent interrupt line. That is safe only while Linux uses a single Baboon child meaningfully. If more subdevices become active, parent-level masking could cause interrupt loss or excessive sharing. The IRQ-clear semantics are also uncertain, so behavior depends on the hardware deasserting status bits correctly.

## Test/Build Signals
Build signal: successful compilation against Baboon headers and linkage into the Mac platform object set. Runtime signals would be PB190 boot logs showing Baboon detection and working IDE/slot-C interrupt delivery without storms or lost interrupts.
