# Research: sources/linux/tools/testing/selftests/kvm/lib/x86/processor.c

## Purpose
Implements the main x86 architecture layer for KVM selftests: page-table creation and walking, TDP mappings, descriptor tables and exception routing, vCPU initialization, CPUID/MSR utilities, state save/restore, SEV address properties, hypercalls, CPU/vendor initialization, and SMM helpers.

## Important APIs/Data Structures
- Global guest/host state includes `exception_handlers`, vendor booleans, `is_forced_emulation_enabled`, and `guest_tsc_khz`.
- Page-table APIs include `virt_arch_pgd_alloc()`, `__virt_pg_map()`, `virt_arch_pg_map()`, `virt_map_level()`, `vm_get_pte()`, `tdp_get_pte()`, `addr_arch_gva2gpa()`, `virt_arch_dump()`, `vm_enable_tdp()`, `tdp_map()`, and `tdp_identity_map_*()`.
- Descriptor and exception APIs include `route_exception()`, `vm_install_exception_handler()`, and `assert_on_unhandled_exception()`.
- vCPU/VM lifecycle APIs include `kvm_arch_vm_post_create()`, `vm_arch_vcpu_add()`, `vm_arch_vcpu_recreate()`, `vcpu_arch_set_entry_point()`, and `vcpu_arch_free()`.
- CPUID/MSR/state APIs include `kvm_get_supported_cpuid()`, `kvm_cpuid_has()`, `kvm_cpuid_property()`, `kvm_get_feature_msr()`, `vcpu_init_cpuid()`, `vcpu_set_cpuid_property()`, `vcpu_set_or_clear_cpuid_feature()`, `vcpu_get_msr()`, `_vcpu_set_msr()`, `vcpu_save_state()`, and `vcpu_load_state()`.
- Miscellaneous APIs include `vcpu_args_set()`, `kvm_get_cpu_address_width()`, `kvm_init_vm_address_properties()`, `kvm_hypercall()`, `xen_hypercall()`, `vm_compute_max_gfn()`, `kvm_selftest_arch_init()`, `sys_clocksource_is_based_on_tsc()`, `setup_smram()`, and `inject_smi()`.

## Control Flow
VM creation initializes descriptor tables, IRQ chip, SEV state when applicable, CPU vendor globals, PMU errata, and guest TSC frequency. vCPU creation allocates a guest stack, creates the vCPU, loads supported CPUID, initializes long-mode SREGS/XCRS, sets RSP/RFLAGS, sets MP state, and refreshes CPUID. Page mapping allocates upper page tables as needed, supports hugepage targets, enforces valid sparsebit-tracked virtual pages and physical limits, and sets C/S bits for protected or shared GPAs. Exception stubs from `handlers.S` enter `route_exception()`, which calls an installed handler, handles magic exception fixups, or fails the guest.

## Dependencies
Includes KVM selftest utility headers, Linux bitmap helpers, PMU, SMM, SVM, SEV, and VMX helpers. Uses KVM ioctls for CPUID, MSR lists, TSC frequency, state components, nested state, and capabilities. Also depends on sparsebit tracking through VM structures and on architecture assembly symbols from `handlers.S`.

## Integration Points
Almost every x86 KVM selftest goes through this layer for VM/vCPU setup. The nested memstress, VMX, SVM, SEV, Hyper-V, PMU, ucall, and memslot tests in this group all depend on its exported helpers. It is also the bridge between common KVM utility code and x86-specific registers, page tables, and guest ABI.

## Risks
The file has a broad blast radius. Page-table code assumes supported mode `VM_MODE_PXXVYY_4K` and cannot walk protected guest page tables. CPUID is cached globally and must not be queried before dynamic xfeature permissions are requested. State migration must complete pending I/O exits before saving. Vendor-specific max-GFN logic avoids AMD/Hygon HyperTransport regions and can be wrong if CPU enumeration changes.

## Test/Build Signals
Build confirms all architecture hooks and ioctl wrappers match. Runtime assertions cover page alignment, canonical addresses, PTE state, CPUID/MSR availability, TSC frequency, and guest exception handling. Downstream x86 selftests are the main integration signal.
