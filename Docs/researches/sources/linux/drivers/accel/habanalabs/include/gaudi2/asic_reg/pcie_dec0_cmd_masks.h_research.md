# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/pcie_dec0_cmd_masks.h

## Purpose
This header defines bitfield masks and shifts for the `PCIE_DEC0_CMD` block, identified as `VSI_CMD`. It documents the software contract of the decoder command engine's `SWREG` register bank, including versioning, command execution pointers, counters, interrupt causes, timeout control, and AXI handshake visibility.

## Important APIs/Data Structures
The important interface is the `PCIE_DEC0_CMD_SWREG*_*_{SHIFT,MASK}` macro families. `SWREG0` and `SWREG1` describe HW version/build date. `SWREG2` carries external normal/abnormal interrupt sources. `SWREG3-14` expose execution counts and AXI transaction counters. `SWREG15` captures work state and live AXI ready/valid bits. `SWREG16-19` control triggers, resets, abort mode, clock gating, IRQ bits, IRQ enables, and timeout cycles. `SWREG20-26` hold command buffer address, length, AXI IDs, burst limits, ready-buffer counts, external interrupt gating, and execution ID.

## Control Flow
There is no executable flow here, but the bitfields imply a host command lifecycle: inspect version registers, stage command buffer address/length and IDs, arm interrupt gating and timeout policy, then assert `SW_START_TRIGGER`. During execution, poll state/AXI counters and handle completion, bus error, timeout, command error, abort, or jump interrupts based on `SWREG17/18`.

## Dependencies
These masks depend on the register offsets in `pcie_dec0_cmd_regs.h`. They also logically depend on decoder driver code knowing which `SWREG` fields are producer-written versus hardware-updated status.

## Integration Points
Any code programming the PCIe-side decoder command engine should pair these masks with `mmPCIE_DEC0_CMD_SWREG*` offsets. They are essential for safe field extraction and composition rather than raw literal bit twiddling.

## Risks
The biggest risk is semantic drift: if software writes status-only fields or misinterprets live AXI handshake bits as latched state, debug conclusions can be wrong. Another hazard is incomplete use of mask macros, especially around timeout enable and interrupt gating, which could leave the engine running without observability.

## Test/Build Signals
Build-time signal is basic preprocessing success and consistent macro names. Runtime validation would come from programming `SWREG` fields through the companion offsets and observing coherent state transitions, interrupt behavior, and counter increments in the decoder command engine.
