# Research: sources/linux/drivers/media/cec/platform/s5p/exynos_hdmi_cec.h

## Purpose
This header declares the Samsung Exynos HDMI CEC register-control helper API used by the S5P CEC driver.

## Important APIs/Data Structures
It forward-declares `struct s5p_cec_dev` and declares helper functions for divider setup, RX enable/reset, interrupt masking/unmasking, full reset, threshold setup, packet copy, logical address programming, status retrieval, pending-bit clearing, and RX buffer copying.

## Control Flow
The header itself has no executable flow. Its declarations define the call boundary where `s5p_cec.c` drives high-level CEC adapter events and IRQ handling while `exynos_hdmi_cecctrl.c` performs MMIO register operations.

## Dependencies
It depends on `s5p_cec.h` providing the concrete device state in implementation users and on the register map in `regs-cec.h` for the helper implementation. The header keeps the driver split compilable as a composite object.

## Integration Points
`s5p_cec.c` includes this header to call all low-level hardware helpers. `exynos_hdmi_cecctrl.c` includes it to provide matching definitions.

## Risks
The prototypes pass raw pointers and buffer lengths, so correctness is enforced by callers and helper implementations rather than the type system. Any signature drift breaks the composite driver build.

## Test/Build Signals
Successful compilation of `s5p-cec.o` confirms declarations match definitions. Runtime evidence is that adapter enable, TX, RX, and IRQ paths resolve to the helper behavior without link or probe failures.
