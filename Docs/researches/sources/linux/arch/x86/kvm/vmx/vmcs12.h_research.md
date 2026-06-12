# Research: sources/linux/arch/x86/kvm/vmx/vmcs12.h

## Purpose
Defines KVM’s packed nested-VMX control structure (`struct vmcs12`), its stable on-wire layout contract, and helper routines for generic field lookup and typed read/write access.

## Important APIs/Data Structures
- `struct vmcs12`: packed representation of the L1-owned VMCS for nested guest L2 execution.
- `VMCS12_REVISION` and `VMCS12_SIZE`: ABI-visible revision/size constants reported to guests.
- `vmx_check_vmcs12_offsets()`: compile-time/runtime offset assertions preserving migration compatibility.
- `get_vmcs12_field_offset()`: sparse-lookup helper using `vmcs12_field_offsets[]`.
- `vmcs12_read_any()` / `vmcs12_write_any()`: typed generic field accessors based on VMCS encoding width.

## Control Flow
- The struct layout is fixed and heavily documented because live migration and userspace save/restore depend on stable offsets.
- `vmx_check_vmcs12_offsets()` validates every exposed field offset against the frozen ABI.
- `get_vmcs12_field_offset()` rejects invalid encodings, bounds-checks the compressed index, applies `array_index_nospec()`, and returns `-ENOENT` when the field is absent.
- The generic read/write helpers cast by field width and operate directly on the packed memory image.

## Dependencies
- `linux/build_bug.h` and `vmcs.h`.
- Runtime lookup arrays populated by `nested_vmx_setup_vmcs12_fields()` in `vmcs12.c`.

## Integration Points
- Central to nested VMX emulation: L1 stores this structure in guest memory, KVM consumes it to build `vmcs02` and emulate VMREAD/VMWRITE.
- Referenced by SGX nested ENCLS interception and VMCS shadowing code.

## Risks
- Layout changes are migration-ABI breaks; the file explicitly warns that existing offsets must never move.
- Generic field access is intentionally low-level; wrong encoding or width use can silently read/write the wrong bytes.
- Sparse lookup depends on `vmcs12.c` staying consistent with this definition.

## Test/Build Signals
- Strong build signal through the exhaustive `CHECK_OFFSET()` assertions.
- Runtime validation comes from nested VMX save/restore compatibility and L1 hypervisor behavior, not from standalone tests.
