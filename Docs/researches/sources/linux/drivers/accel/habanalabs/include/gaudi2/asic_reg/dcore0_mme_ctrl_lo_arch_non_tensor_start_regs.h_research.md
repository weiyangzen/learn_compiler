# Research: sources/linux/drivers/accel/habanalabs/include/gaudi2/asic_reg/dcore0_mme_ctrl_lo_arch_non_tensor_start_regs.h

## Purpose
This header covers the front half of the low MME non-tensor descriptor. It exposes the address pairs for brains/header metadata plus separate EUS master/slave configuration registers that appear before the tensor windows.

## Important APIs/Data Structures
Key symbols are `BRAINS_LOW/HIGH`, `HEADER_LOW/HIGH`, and `EUS_MASTER/SLAVE`, six register macros spanning 0x40CB028 through 0x40CB03C. Together they act as a compact descriptor prefix for non-tensor sideband data.

## Control Flow
The implied flow is early descriptor initialization. Software points the hardware at control metadata buffers here, configures master/slave EUS behavior, and then continues into tensor and end-of-descriptor registers before dispatch.

## Dependencies
The header is standalone at the C level. It depends conceptually on the matching end header, because both represent a single non-tensor descriptor split across two generated files.

## Integration Points
It integrates most directly with `dcore0_mme_ctrl_lo_arch_non_tensor_end_regs.h`, the tensor/base-address headers, and the top-level command register definitions in `dcore0_mme_ctrl_lo_regs.h`.

## Risks
Because it is only the start slice of a larger descriptor, partial programming is a real risk: callers can fill these start registers and forget the end registers. Address-pair mismatch is another common hazard.

## Test/Build Signals
Compilation only checks name availability. Runtime validation comes from descriptor tracing or firmware diagnostics showing the expected brains/header pointers and EUS settings before execution begins.

