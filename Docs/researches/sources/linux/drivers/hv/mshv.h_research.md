# Research: sources/linux/drivers/hv/mshv.h

## Purpose
This small private header provides shared declarations for MSHV code that can be linked into more than one Hyper-V/MSHV module. It exposes common VP-register and partition-property hypercall helpers and a reserved-field validation macro used by ioctl paths.

## Important APIs/Data Structures
- `mshv_field_nonzero(STRUCT, MEMBER)` uses `memchr_inv()` and `sizeof_field()` to check that a reserved member in a copied user structure is all zero.
- `hv_call_get_vp_registers()` batches `HVCALL_GET_VP_REGISTERS` requests for a VP and fills an array of `struct hv_register_assoc`.
- `hv_call_set_vp_registers()` batches `HVCALL_SET_VP_REGISTERS` requests from an array of register associations.
- `hv_call_get_partition_property()` reads a scalar Hyper-V partition property.

## Control Flow
This header only declares interfaces. The implementations in `mshv_common.c` use per-CPU Hyper-V input/output pages, local IRQ disabling, rep hypercalls for VP registers, and a direct hypercall for partition properties. Callers in `mshv_root_main.c`, `mshv_synic.c`, and state/ioctl paths use these helpers instead of building those hypercalls directly.

## Dependencies
It depends on `linux/stddef.h` for `sizeof_field()`, `linux/string.h` for `memchr_inv()`, and `hyperv/hvhdk.h` for Hyper-V register, VTL, and property ABI types.

## Integration Points
`mshv_root_main.c` wraps the register helpers in `mshv_get_vp_registers()` and `mshv_set_vp_registers()` with VTL zero input for normal root-module operations. `mshv_synic.c` uses `hv_call_get_vp_registers()` to discover an ARM64 reserved SINT interrupt ID when there is no fixed hypervisor callback vector. Ioctl handlers use `mshv_field_nonzero()` to reject nonzero reserved bytes in user ABI structs.

## Risks
The reserved-field macro evaluates structure member addresses, so it should only be used on fully initialized local copies of user ABI structs. The hypercall declarations expose raw ABI-oriented inputs; callers must validate counts, VTL selection, and buffer ownership before calling.

## Test/Build Signals
This header builds when any consumer of the common MSHV helpers is enabled. Link success depends on `mshv_common.c` providing the exported symbols. Runtime signals include correct reserved-field rejection in ioctl paths and successful VP register/property access during VP scheduling, state management, and SynIC setup.
