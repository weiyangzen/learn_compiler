# Research: sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_debug.c

## Purpose

`kfd_debug.c` implements KFD debugger and runtime trap support. It records and reports queue/device/process exceptions, signals debugger event file descriptors, bridges selected exceptions to the HSA runtime, programs shader-debug trap state, manages hardware address watchpoints, controls wave launch behavior, coordinates runtime enable/disable handshakes, and builds debugger snapshots.

## Important APIs/Data Structures

- Event APIs include `kfd_dbg_ev_query_debug_event`, `kfd_dbg_ev_raise`, `kfd_set_dbg_ev_from_interrupt`, `debug_event_write_work_handler`, and `kfd_dbg_set_enabled_debug_exception_mask`.
- Runtime forwarding uses `kfd_dbg_send_exception_to_runtime`.
- Trap lifecycle APIs include `kfd_dbg_trap_enable`, `kfd_dbg_trap_activate`, `kfd_dbg_trap_deactivate`, and `kfd_dbg_trap_disable`.
- Hardware programming APIs include `kfd_dbg_set_mes_debug_mode`, wave launch override/mode setters, and address watch set/clear helpers.
- Query APIs include `kfd_dbg_trap_query_exception_info` and `kfd_dbg_trap_device_snapshot`.
- Key state is stored in `struct kfd_process` fields such as `debug_trap_enabled`, `dbg_ev_file`, `exception_enable_mask`, `exception_status`, `runtime_info`, `dbg_flags`, and `runtime_enable_sema`.
- Per-device debug state uses `struct kfd_process_device` fields including `exception_status`, `vm_fault_exc_data`, `watch_points`, `alloc_watch_ids`, `spi_dbg_override`, `spi_dbg_launch_mode`, and MES process-context buffers.

## Control Flow

Exception delivery starts in `kfd_dbg_ev_raise()` or `kfd_set_dbg_ev_from_interrupt()`. The raise path requires an enabled debug trap, locks `event_mutex`, stores the event into device, process, or queue exception status, optionally saves memory-violation exception data, and writes `'.'` to the debugger event file directly or via scheduled work if the event is subscribed. Interrupt-originated events first locate the process by PASID, attempt debugger delivery, and if the debugger is not subscribed may forward queue exceptions to the runtime or evict and signal VM faults for memory violations.

Debug event query scans queue exceptions first, then device exceptions, then process exceptions. It intersects each status with the enabled exception mask, returns the first matching source and status, clears requested bits, and returns `-EAGAIN` when no enabled event is pending.

Trap enable validates SOC15/GWS constraints, obtains the event file, activates immediately if runtime is already enabled, holds an extra process reference for the debug session, sets `debug_trap_enabled`, and copies runtime info to userspace. Activation applies CWSR workarounds, reserves legacy debug VMIDs where needed, disables GFX off while programming trap registers, sets trap-debug flags, and refreshes either runlists or MES debug mode. Deactivation resumes queues, cancels pending event work, clears watchpoints and launch mode/flags, disables trap registers, releases debug VMIDs, refreshes scheduling state, and unwinds workarounds.

Address watch setup allocates one of four watchpoint ids under the device watchpoint spinlock, optionally locks/unmaps HWS scheduling, programs the hardware watch for each XCC while GFX off is disabled, then refreshes DQM or MES state. Clear performs the reverse and releases the watch id.

Wave launch override and launch mode validate requested modes/masks, program all PDDs through KGD callbacks, and refresh scheduling/MES debug state. Debug flags are checked against topology capabilities before updating process flags and are rewound if refresh fails.

Exception-info and device-snapshot queries lock `event_mutex`, locate the relevant queue/device/process source, copy optional memory-fault or runtime information to userspace, optionally clear exception bits, and return sizes/counts using caller-provided entry-size limits.

## Dependencies

The file depends on `kfd_debug.h`, device queue manager debug helpers, topology lookups, KFD process/queue structures, Linux file and workqueue APIs, and UAPI debug/runtime structures from `kfd_ioctl.h` and `kfd_sysfs.h`. Hardware-specific operations flow through `kfd2kgd` callbacks, amdgpu MES APIs, GFX-off control, VMID reservation/release, queue suspend/resume, runlist refresh, and KFD event/runtime signaling helpers.

## Integration Points

- `kfd_chardev.c` calls these functions from the `AMDKFD_IOC_DBG_TRAP` and runtime-enable ioctl paths.
- Interrupt handling calls `kfd_set_dbg_ev_from_interrupt()` to convert hardware trap interrupts into debugger or runtime notifications.
- Queue creation and runtime state changes raise debugger-visible events through `kfd_dbg_ev_raise()`.
- Topology capability fields gate debug flags and populate device snapshots.
- MES-enabled devices use `amdgpu_mes_set_shader_debugger`; non-MES paths refresh DQM runlists.
- Memory violation exceptions integrate with process eviction and VM-fault event signaling.

## Risks

- Debug activation is all-or-nothing across PDDs and must unwind partial hardware state correctly on failures.
- Event state spans queue, device, and process status fields; missed locking or inconsistent clearing can lose or duplicate events.
- The debugger event file is written from normal context and workqueue context; lifetime is protected by canceling work before `fput`.
- Address watchpoint allocation is limited to four ids and shared at device level; ownership checks must remain strict.
- Hardware capability conditionals for per-VMID debug, RLC restore, GWS support, CWSR workarounds, and TTMP setup are version-sensitive.
- Runtime handshakes temporarily drop `p->mutex` around semaphore waits, so state transitions must tolerate interruption and retry.

## Test/Build Signals

- Build coverage should include MES and non-MES configurations and devices with/without per-VMID debug support.
- Debugger tests should cover trap enable/disable/activate/deactivate, event-fd signaling, exception-mask changes, event query ordering, and cleanup after target exit.
- Interrupt tests should cover queue traps, device memory violations, unsubscribed debugger events, runtime forwarding, and VM-fault signaling.
- Hardware integration tests should cover wave launch override/mode, debug flags against topology capabilities, and address watch set/clear over multiple XCCs.
- Snapshot/query tests should validate size negotiation, exception clearing, missing-source errors, and memory-violation payload copying.
