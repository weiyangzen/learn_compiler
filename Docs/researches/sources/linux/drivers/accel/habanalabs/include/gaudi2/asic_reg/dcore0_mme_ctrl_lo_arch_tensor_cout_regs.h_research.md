# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_tensor_cout_regs.h

## Purpose
This header supplies the tensor-shape descriptor registers for tensor `COUT` in the low MME control block. It is the geometric companion to the base-address and AGU-offset headers, describing how many valid elements exist, how loops advance, what ROI is active, and where each tensor starts.

## Important APIs/Data Structures
The file exposes 22 contiguous `MME_TENSOR` register macros at 0x40CB0F0 through 0x40CB144: five `VALID_ELEMENTS` entries, five `LOOP_STRIDE` entries, four `ROI_SIZE` entries, four `SPATIAL_STRIDES` entries, and four `START_OFFSET` entries. That set behaves like a fixed-rank tensor descriptor encoded directly as registers rather than a typed struct.

## Control Flow
There is no local execution path. The implied flow is that software writes the base address for tensor `COUT`, fills these rank/stride/offset registers, then assigns AGU offsets and finally triggers execution through the main control registers.

## Dependencies
The header is self-contained at compile time. At runtime it depends on the matching base-address header and the correct AGU lane headers so that stride and offset semantics match the stream being programmed.

## Integration Points
Integration points are `dcore0_mme_ctrl_lo_arch_base_addr_regs.h`, the AGU lane headers, `dcore0_mme_ctrl_lo_arch_non_tensor_*`, and `dcore0_mme_ctrl_lo_regs.h`. The same register pattern repeated for `A`, `B`, and `COUT` suggests common descriptor-building code should treat them uniformly.

## Risks
Because the register pattern is mechanically repeated across tensors, copy-paste mistakes between `COUT` and the other tensor windows are likely. Shape/stride inconsistencies can also cause silent incorrect addressing rather than immediate faults.

## Test/Build Signals
The main build signal is that the header exports a complete 22-register window. Practical runtime checks are descriptor dumps, hardware traces, or correctness tests that confirm ROI clipping and multi-dimensional stepping match the programmed tensor layout.

