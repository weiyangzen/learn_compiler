# Research: sources/linux/arch/powerpc/include/asm/fsl_hcalls.h

## Purpose
Defines the Freescale vendor hypercall ABI and provides inline wrappers for common calls. It is the contract layer between guest/kernel code and the Freescale hypervisor entry point.

## Important APIs/Data Structures
- `FH_*` constants define vendor call numbers, limits, and partition/core states.
- `FH_HCALL_TOKEN(num)` builds the vendor-specific ePAPR token.
- Inline wrappers such as `fh_partition_get_dtprop()`, `fh_partition_start()`, `fh_dma_enable()`, `fh_get_core_state()`, and `fh_claim_device()` marshal arguments into registers.
- `struct fh_sg_list` models scatter-gather elements used by `fh_partition_memcpy()`.

## Control Flow
- Each wrapper loads `r11` with the hypercall token, places arguments in `r3` and above, then branches to `epapr_hypercall_start`.
- 64-bit physical addresses are split into high and low halves when `CONFIG_PHYS_64BIT` is enabled.
- Return status is read from `r3`, and some wrappers copy output values back from other registers or caller-provided pointers.

## Dependencies
- Depends on ePAPR hypercall definitions from `asm/epapr_hcalls.h`.
- Uses PowerPC register constraints and endianness helpers from `asm/byteorder.h`.
- Requires Linux types and errno values.

## Integration Points
- Partition-management, device-tree update, DMA control, VMPIC, NMI, nap-state, and reset code all consume this header.
- The wrappers are designed for callers that already know hypervisor handles and guest-physical addresses.

## Risks
- Register packing is architecture-sensitive; small calling-convention mistakes would silently call the wrong ABI.
- Physical-address splitting and buffer-length handling are easy places for truncation bugs.
- These calls are high impact: wrong partition or device handles can disrupt virtualization state.

## Test/Build Signals
- Inline assembly is compile-tested whenever Freescale hypervisor support is built.
- Runtime validation comes from hypervisor return codes and feature-specific integration tests.
- The header includes explicit maximum path/property sizes to constrain allocation and payload handling.
