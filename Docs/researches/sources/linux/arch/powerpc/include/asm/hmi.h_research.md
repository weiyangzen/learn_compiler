# Research: sources/linux/arch/powerpc/include/asm/hmi.h

## Purpose
Defines the small PowerPC interface used to coordinate Hypervisor Maintenance Interrupt handling, especially timebase resynchronization and guest-exit coordination on subcore-based systems.

## Important APIs/Data Structures
- `CORE_TB_RESYNC_REQ_BIT` and `MAX_SUBCORE_PER_CORE` define synchronization metadata.
- `struct sibling_subcore_state` stores shared per-core flags plus per-subcore guest residency bits.
- `wait_for_subcore_guest_exit()`, `wait_for_tb_resync()`, and `hmi_handle_debugtrig()` are the exported entry points.

## Control Flow
- On `CONFIG_KVM_BOOK3S_HV_POSSIBLE`, HMI handlers can block until sibling subcores leave guest mode or until timebase resynchronization completes.
- Without HV KVM support, the wait helpers compile to no-ops.
- `hmi_handle_debugtrig()` is the non-conditional debug-trigger handler entry.

## Dependencies
- Depends on KVM HV capability configuration and on `struct pt_regs` for debug-trigger handling.

## Integration Points
- Used by PPC64 HMI exception handling and by KVM HV code that must prevent timebase corruption across sibling threads.

## Risks
- The coordination model assumes correct shared-state ownership per core.
- Bugs here affect machine-check/HMI recovery paths, which are already difficult to test and diagnose.

## Test/Build Signals
- Compile-time coverage depends on `CONFIG_KVM_BOOK3S_HV_POSSIBLE`.
- Runtime issues would appear during HMI recovery, especially on systems with subcore TB resync requirements.
