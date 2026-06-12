# Research: sources/linux/tools/testing/selftests/kvm/x86/amx_test.c

## Purpose
This x86_64 selftest validates KVM save/restore behavior for Intel AMX tile state and XFD-driven `#NM` handling. It checks tile CPUID properties, tiledata preservation across userspace exits and VM recreation, `KVM_SET_XSAVE` behavior while XFD disables tiledata, and `IA32_XFD_ERR` state after a tile access fault.

## Important APIs/data structures
`struct tile_config`, `struct tile_data`, and `struct xtile_info` model AMX tile configuration and saved tiledata. Inline wrappers issue `ldtilecfg`, `tileloadd`, `tilerelease`, and `xsavec`. Sync flags such as `TEST_SAVE_TILEDATA`, `TEST_COMPARE_TILEDATA`, `TEST_RESTORE_TILEDATA`, and `TEST_SAVE_RESTORE` tell the host which action to take at each guest sync.

## Control flow
`main()` requests AMX tiledata permission before CPUID caching, requires XFD, XSAVE, AMX_TILE, XTILECFG, XTILEDATA, and XTILEDATA_XFD, creates a VM, allocates guest pages for tile config, tiledata, and xsave, then loops on guest ucalls. At selected syncs it saves vCPU state, compares saved TMM0 bytes with guest tiledata, restores tiledata with `vcpu_xsave_set()`, or saves and recreates the VM before loading state. The guest validates CPUID tile properties, enables AMX by clearing XFD, loads config and tiledata, toggles XFD, performs XSAVEC checks, deliberately triggers `#NM` with XFD[18] set, verifies CR0.TS and XFD_ERR behavior, clears the error, re-enables AMX, and confirms tiledata can be loaded again.

## Dependencies
The test depends on Intel AMX hardware/virtualization support, XSAVE/XFD MSRs, KVM selftest x86 state save/restore helpers, VMX/x86 processor helpers, and permission acquisition through `vm_xsave_require_permission()`.

## Integration points
It targets KVM's xstate migration path: `vcpu_save_state()`, `vcpu_load_state()`, `vcpu_xsave_set()`, `kvm_vm_release()`, and `vm_recreate_with_one_vcpu()`. It also validates guest-visible architectural exception behavior by using `kvm_asm_safe()` to capture `NM_VECTOR`.

## Risks
AMX is often disabled by default and requires xsave permission before supported CPUID is cached. The test assumes specific AMX properties, including tile offset 2816, tiledata size 8192, eight tile registers, 1024 bytes per tile, and 64 bytes per row. It currently saves `tile_state` before later comparison/restoration; if an earlier save sync is skipped due to feature behavior, host-side comparison would dereference null.

## Test/build signals
The test has no kselftest plan and reports progress to stderr at each sync. Success reaches `UCALL_DONE`; failures are guest assertions, xstate comparison failures, or register mismatch after VM state reload. It is x86_64-only.
