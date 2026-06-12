# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_debug.h

## Purpose

`kfd_debug.h` declares the KFD debugger/runtime trap interface used across the AMD KFD driver and provides inline hardware capability predicates for debug support decisions. It is the shared contract between ioctl dispatch, interrupt handling, queue/runtime code, and the debugger implementation in `kfd_debug.c`.

## Important APIs/Data Structures

- Lifecycle declarations: `kfd_dbg_trap_enable`, `kfd_dbg_trap_disable`, `kfd_dbg_trap_activate`, and `kfd_dbg_trap_deactivate`.
- Event declarations: `kfd_dbg_ev_query_debug_event`, `kfd_dbg_ev_raise`, `kfd_set_dbg_ev_from_interrupt`, `debug_event_write_work_handler`, and `kfd_dbg_set_enabled_debug_exception_mask`.
- Control declarations: wave launch override/mode, device address watch set/clear, debug flag setting, exception-info query, runtime exception forwarding, MES debug mode, and device snapshot.
- Inline predicates include `kfd_dbg_is_per_vmid_supported`, `kfd_dbg_is_rlc_restore_supported`, `kfd_dbg_has_cwsr_workaround`, `kfd_dbg_has_gws_support`, and `kfd_dbg_has_ttmps_always_setup`.
- The declarations depend on `struct kfd_process`, `struct kfd_process_device`, and `struct kfd_node` from `kfd_priv.h`.

## Control Flow

This header does not own runtime control flow, but its inline predicates shape control flow in callers. Per-VMID debug support is enabled for selected GC 9.4.x/9.5.0 versions and GC 11 or newer. RLC restore support excludes specific GC 10.1.x versions. GWS support excludes firmware-version ranges and CWSR workaround devices. TTMP setup defaults depend on GC version and MES scheduler version. Callers use these predicates before programming debug trap registers, reserving VMIDs, enabling MES debug mode, allowing GWS queue allocation, or deciding runtime TTMP behavior.

## Dependencies

The header includes `kfd_priv.h` for KFD core structures and uses `KFD_GC_VERSION`, `IP_VERSION`, `AMDGPU_MES_VERSION_MASK`, and firmware/version fields reachable from `struct kfd_node`. It also references user pointer types in function declarations.

## Integration Points

- `kfd_chardev.c` uses the declared APIs for debug-trap ioctl subcommands and runtime enable/disable.
- `kfd_debug.c` implements the declared functions and uses the inline predicates internally.
- Queue/GWS allocation code uses `kfd_dbg_has_gws_support` and `kfd_dbg_has_cwsr_workaround` to reject incompatible debug scenarios.
- Interrupt paths can include the header to raise debugger events from hardware exceptions.
- MES and DQM code paths depend on the capability predicates to pick hardware programming flows.

## Risks

- The inline version predicates are hardware policy. Incorrect GC or firmware thresholds can disable valid debug functionality or allow unsupported programming sequences.
- Because the predicates are header inlines, changes affect all translation units immediately and can alter behavior outside `kfd_debug.c`.
- `kfd_dbg_has_gws_support()` combines firmware checks and CWSR-workaround exclusion; future firmware naming/version changes require careful updates.
- Function declarations expose user pointers and size pointers; implementation and callers must agree on copy semantics and size negotiation.

## Test/Build Signals

- Compile tests should include all users of `kfd_debug.h` to catch signature drift.
- Hardware matrix tests should validate predicate results for GC 9.0.1, 9.4.x, 9.5.0, 10.1.x, 11.x, and 12.x devices with representative firmware versions.
- Debug ioctl tests should indirectly confirm that unsupported GWS, RLC restore, per-VMID, and TTMP combinations are accepted or rejected as intended.
- Static review should focus on version comparisons and firmware thresholds whenever new ASIC support is added.
