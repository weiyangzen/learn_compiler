# Research: sources/linux/drivers/comedi/drivers/ni_tio_internal.h

## Purpose
`ni_tio_internal.h` is the private register-definition and helper header shared by `ni_tio.c` and `ni_tiocmd.c`. It translates the public register enum into per-counter register selectors and names almost every bitfield used to program NI counter hardware.

## Important APIs and Data Structures
- The bulk of the file is macro definitions for register selection and bitfield packing, such as `NITIO_CMD_REG(x)`, `NITIO_MODE_REG(x)`, `NITIO_INPUT_SEL_REG(x)`, `NITIO_CNT_MODE_REG(x)`, `NITIO_GATE2_REG(x)`, `NITIO_DMA_CFG_REG(x)`, and `NITIO_INT_ENA_REG(x)`.
- Mode and source bits are expressed symbolically through macros like `GI_ARM`, `GI_LOAD`, `GI_GATING_MODE(x)`, `GI_OUTPUT_MODE(x)`, `GI_SRC_SEL(x)`, `GI_GATE_SEL(x)`, `GI_CNT_MODE(x)`, `GI_GATE2_SEL(x)`, and `GI_TC_INTERRUPT_ENABLE(x)`.
- The only inline logic is `ni_tio_counting_mode_registers_present()`, which centralizes the rule that E-series hardware lacks the newer counting-mode registers.
- It also declares the lower-level helpers that the implementation files share: `ni_tio_write()`, `ni_tio_read()`, `ni_tio_set_bits()`, `ni_tio_get_soft_copy()`, `ni_tio_arm()`, `ni_tio_set_gate_src()`, and `ni_tio_set_gate_src_raw()`.

## Control Flow
- This header contains almost no runtime flow. Its effect is compile-time normalization: implementation code uses these symbolic macros rather than open-coded shifts and masks.
- The inline `ni_tio_counting_mode_registers_present()` acts as a small policy gate that controls whether variant-specific paths should touch count-mode registers at runtime.

## Dependencies
- Includes `ni_tio.h`, so it extends the public NI counter contract rather than standing alone.
- Assumes Linux bit operations (`BIT`) and Comedi/NI route encodings provided transitively through the public header and its includes.

## Integration Points
- `ni_tio.c` uses these definitions for all register shadowing, route conversion, and instruction handlers.
- `ni_tiocmd.c` uses the same bit names to configure DMA, interrupts, acknowledgment, and buffered command behavior. The shared header keeps those two translation units aligned on register semantics.

## Risks
- This file is a single point of truth for hardware bit encoding. Any bad mask or shift here propagates silently into every counter operation.
- Because much of the hardware family behavior is encoded in macros rather than typed helpers, misuse is easy if future callers combine incompatible fields or reuse a macro on the wrong variant.
- The presence of both variant-specific and common masks increases the risk of subtle misuse, especially around prescaler, alternate-sync, and gate2/source-subselect handling.

## Test and Build Signals
- The include guard and the dense macro catalog indicate this file is intended as a private ABI between two implementation units.
- There are no runtime tests here. Validation depends on successful compilation and on the two implementation files producing correct register values when linked against hardware-facing parent drivers.
