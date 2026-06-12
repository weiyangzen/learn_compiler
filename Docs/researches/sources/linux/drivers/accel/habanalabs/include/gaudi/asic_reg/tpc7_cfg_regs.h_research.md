# Research: sources/linux/drivers/accel/habanalabs/include/gaudi/asic_reg/tpc7_cfg_regs.h

## Purpose
This auto-generated header defines the memory-mapped register addresses for the Gaudi `TPC7_CFG` block, the configuration register file for Tensor Processor Core 7. It is a static hardware contract used by low-level driver code to program tensor descriptors, kernel execution parameters, synchronization objects, and queue-manager-facing launch state for one specific TPC instance.

## Important APIs/data structures
There are no functions or C structs in this file. The effective API is the register namespace formed by `#define mmTPC7_CFG_*` constants.

Important register families visible from the symbol names:
- `mmTPC7_CFG_KERNEL_TENSOR_<n>_*`: per-tensor base address, padding, config, and per-dimension size/stride programming. The file shows repeated blocks for many tensor slots, each with dimensions `0..4`, implying a fixed multidimensional tensor descriptor layout.
- `mmTPC7_CFG_SYNC_OBJECT_MESSAGE`, `mmTPC7_CFG_SYNC_OBJECT_ADDR`, `mmTPC7_CFG_KERNEL_BASE_ADDRESS_LOW/HIGH`, `mmTPC7_CFG_TID_BASE_DIM_*`, `mmTPC7_CFG_TID_SIZE_DIM_*`: launch and synchronization metadata for dispatching a kernel.
- `mmTPC7_CFG_QM_*`: queue-manager-visible state, including tensor index descriptors, kernel config/ID, and a bank of `SRF` registers (`SRF_0..SRF_31`) that appear to expose scalar or special register-file inputs.

## Control flow
This header has no executable control flow. The operational flow is external and data-driven:
1. Driver code selects TPC7 as a target engine.
2. Software writes tensor descriptors into the `KERNEL_TENSOR_*` register banks.
3. Software writes kernel identity, thread-index dimensions, and synchronization addresses/messages.
4. Queue-manager or firmware logic consumes those programmed registers to issue work on the TPC.

Within this file, register ordering strongly suggests the intended programming sequence: tensor descriptors first, then execution/synchronization fields, then queue-manager-specific launch state near the end of the map.

## Dependencies
Direct dependencies are minimal:
- Standard C preprocessor support for the `#define` constants.
- External inclusion by driver code that performs MMIO writes.

Implicit dependencies:
- Correct MMIO helpers and base-address calculation in surrounding driver code.
- Other Gaudi headers that define masks/bitfields for interpreting the values written here; this file provides addresses only.

## Integration points
Key integration points inferred from naming:
- Gaudi command submission and scheduler code that prepares TPC workloads.
- Queue-manager logic, because the tail of the file contains `QM_*` launch-facing registers.
- Tensor descriptor builders that translate runtime tensor metadata into base, stride, size, and padding values.
- Synchronization infrastructure via `SYNC_OBJECT_*` registers.

The file is instance-specific for `TPC7`, so sibling TPC configuration headers likely share the same layout with different base addresses.

## Risks
- Because the file is auto-generated and address-only, misuse is easy: wrong register ordering, missing companion mask definitions, or confusion between `TPC7_CFG` and another TPC instance would silently program the wrong hardware block.
- Register names imply repeated descriptor layouts. Off-by-one tensor-slot or dimension indexing in caller code would be difficult to diagnose from this header alone.
- No field masks are present, so consumers must know the binary layout from other headers or hardware documentation.
- The file comment explicitly marks it as generated and not to be edited; local manual edits would likely be overwritten.

## Test/build signals
- The header is syntactically simple and should compile anywhere it is included.
- There are no inline assertions, enums, or structs that provide self-checking compile-time signals.
- Practical validation is integration-level: successful build inclusion, correct MMIO programming in driver code, and hardware bring-up or runtime tests that exercise TPC7 kernel launches.

