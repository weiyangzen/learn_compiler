# Research: sources/linux/arch/x86/platform/uv/uv_nmi.c

## Purpose
This file implements SGI/HPE UV system-wide NMI handling, including hub-based and hubless detection paths, coordinated cross-CPU dump/kdump/debug actions, statistics, and tunable behavior through module parameters.

## Important APIs/Data Structures
- Per-hub state is tracked through `struct uv_hub_nmi_s *` arrays, and per-CPU state through `DEFINE_PER_CPU(struct uv_cpu_nmi_s, uv_cpu_nmi)`.
- `uv_nmi_setup_mmrs()` selects the correct NMI status/clear registers depending on UV generation.
- `uv_check_nmi()`, `uv_set_in_nmi()`, and `uv_clear_nmi()` manage recognition and ownership of a system NMI event.
- `uv_nmi_wait()`, `uv_nmi_wait_cpus()`, `uv_nmi_nr_cpus_ping()`, and `uv_nmi_cleanup_mask()` coordinate entry of all CPUs into the handler.
- Action handlers include `uv_nmi_kdump()`, `uv_nmi_dump_state()`, `uv_nmi_action_health()`, and `uv_call_kgdb_kdb()`.
- `uv_handle_nmi()` and `uv_handle_nmi_ping()` are the registered NMI handlers.

## Control Flow
- Setup builds per-node hub state, optionally initializes hubless PCH routing, chooses the correct MMR handshake path, and registers NMI handlers on `NMI_UNKNOWN` and `NMI_LOCAL`.
- On an NMI, the primary handler first determines whether it is a UV system NMI, elects a master CPU, optionally attempts kdump, then waits for the rest of the CPUs to enter or be forced in with NMI IPIs.
- Once synchronized, the chosen action dumps IPs, full stacks, health summaries, or enters KGDB/KDB.
- Exit clears per-CPU state, clears the hub/PCH NMI flag once per hub, resets global synchronization state, and touches watchdogs.

## Dependencies
- Depends on UV hub and hubless register definitions, APIC/NMI internals, crash dump support, KGDB/KDB support, CPU topology APIs, and work with watchdog infrastructure.

## Integration Points
- Hooks directly into the x86 NMI handler chain.
- Uses UV hub MMIO or PCH GPIO PCR state to detect BMC-generated external NMIs.
- Interacts with crash dump, console logging, and kernel debuggers for postmortem actions.

## Risks
- This is complex global coordination code executed in NMI context; races or deadlocks are especially costly.
- Hubless support writes PCH GPIO PCR registers directly and assumes board ownership rules.
- Many tunables affect timing and synchronization on large systems, so performance and correctness are hardware-scale sensitive.

## Test/Build Signals
- Built with `CONFIG_X86_UV`.
- Runtime signals include NMI action logs, health summaries, CPU-count synchronization logs, and optional module parameters for counters and tuning.
