# Research: sources/linux/arch/x86/kvm/vmx/vmcs12.c

## Purpose
Builds the runtime lookup table that maps VMCS field encodings to offsets inside KVM’s packed `struct vmcs12`, filtered by host VMX capabilities so nested VMX only exposes supported fields.

## Important APIs/Data Structures
- `kvm_supported_vmcs12_field_offsets[]`: static sparse table from VMCS encoding to struct offset.
- `vmcs12_field_offsets[]` and `nr_vmcs12_fields`: runtime-populated exported lookup data.
- `cpu_has_vmcs12_field()`: capability gate for feature-dependent fields.
- `nested_vmx_setup_vmcs12_fields()`: initialization routine that finalizes the exported table.

## Control Flow
- The static table is populated with `FIELD()` and `FIELD64()` macros that encode struct offsets for every supported VMCS12 field.
- `cpu_has_vmcs12_field()` selectively suppresses fields requiring VPID, posted interrupts, EPT, VMFUNC, XSAVES, ENCLS VM-exit, CET, and similar host features.
- `nested_vmx_setup_vmcs12_fields()` walks the sparse table at init time, copies only valid/supported entries into `vmcs12_field_offsets[]`, and tracks the highest populated index in `nr_vmcs12_fields`.

## Dependencies
- `vmcs12.h` for the packed structure definition and encoding helpers.
- VMX capability predicates such as `cpu_has_vmx_ept()`, `cpu_has_vmx_posted_intr()`, and `cpu_has_load_cet_ctrl()`.

## Integration Points
- Consumed by `get_vmcs12_field_offset()` in `vmcs12.h` and by nested VMX emulation code that needs arbitrary VMREAD/VMWRITE access into VMCS12 memory.
- Feature filtering here determines the nested-VMX ABI exposed to L1 hypervisors.

## Risks
- Any mismatch between the table and `struct vmcs12` offsets corrupts nested state access.
- Capability filtering must track host VMX support exactly; exposing unsupported fields or hiding required ones breaks L1 hypervisors in hard-to-debug ways.

## Test/Build Signals
- Build-time signal is strong because the table references named struct members and VMCS encodings directly.
- Runtime validation comes from nested VMX selftests and successful L1 VMREAD/VMWRITE behavior on feature-variable systems.
