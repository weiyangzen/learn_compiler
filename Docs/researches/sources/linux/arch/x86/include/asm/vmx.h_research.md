# Research: sources/linux/arch/x86/include/asm/vmx.h

## Purpose
This header is the main x86 VMX architecture definition file. It describes VMCS layout, control-bit encodings, execution-control constants, exit qualifications, EPT/VPID metadata, VM-instruction error codes, and helper functions used by VMX-capable hypervisor code such as KVM.

## Important APIs/data structures
- `struct vmcs_hdr` and `struct vmcs` define the in-memory VMCS header format and flexible payload container.
- `VMCS_CONTROL_BIT(x)` maps `VMX_FEATURE_*` numbers to per-control-register bit positions.
- Large groups of control macros define primary, secondary, and tertiary execution controls plus pin-based, entry, and exit controls, for example `CPU_BASED_*`, `SECONDARY_EXEC_*`, `TERTIARY_EXEC_*`, `VM_EXIT_*`, and `VM_ENTRY_*`.
- The `vmx_basic_*()` and `vmx_misc_*()` helpers decode capability MSRs such as VMCS revision, size, memory type, preemption-timer rate, CR3 target count, and MSEG revision.
- `enum vmcs_field` enumerates VMCS field encodings for guest state, host state, control fields, exit information, and address fields.
- The header defines many decoding macros for interruption info, guest interruptibility, activity states, control-register and debug-register exit qualifications, APIC-access qualifications, segment access-rights, VPID/EPT capabilities, and EPT violation bits.
- `struct vmx_msr_entry` defines the packed format for VM-entry/exit MSR load-store lists.
- `vmx_eptp_page_walk_level()` interprets the EPTP page-walk length encoding.

## Control flow
The header is mostly declarative, but the intended control flow is clear: VMX code reads hardware capability MSRs, decodes them with the helper functions and bit macros, builds VMCS control fields using the exported constants, enters guests, and later interprets VM exits using the field encodings and exit-qualification macros. EPT setup code also derives page-walk levels and permission bits from the EPTP/EPT helpers here. The inline helpers are deliberately small and assume callers pre-validated inputs where noted.

## Dependencies
- Includes kernel bitops, bug helpers, and type definitions.
- Includes `uapi/asm/vmx.h`, trap-number definitions, and `asm/vmxfeatures.h`.
- Several macros rely on definitions from the included UAPI header, e.g. event types and KVM memory-slot constants.
- Uses `WARN_ON_ONCE`, `static_assert`, `BIT`, `BIT_ULL`, and `GENMASK_ULL`.

## Integration points
- KVM’s Intel VMX backend is the primary consumer: it uses these constants to construct VMCS state, decode exits, and manage EPT/VPID resources.
- Capability discovery logic integrates through the helper functions that decode VMX MSRs.
- VM-entry/exit emulation, APIC virtualization, posted interrupts, processor trace virtualization, and SGX-related exit handling all depend on the macros here.

## Risks
- This is a high-density architectural contract. A single incorrect constant can break guest entry, exit decoding, interrupt injection, or EPT permissions.
- The file mixes raw hardware encodings, KVM-private memslot IDs, and helper logic. Consumers must understand which values are architectural and which are kernel policy.
- Some helpers rely on caller-side validation, such as `vmx_eptp_page_walk_level()`. Passing malformed data can trigger warnings or incorrect interpretation.
- Because many definitions mirror Intel VMX spec tables, errors may compile cleanly yet fail only under specific guest workloads.

## Test/build signals
- Build signal: VMX-capable x86 virtualization code must compile with these field names and bit definitions intact.
- Runtime signal: successful guest launch, clean exit decoding, and correct EPT/VPID behavior are the practical validation of these definitions.
- Diagnostics signal: warnings from `vmx_eptp_page_walk_level()` or mismatches in VM-instruction error handling would suggest capability or encoding drift.
