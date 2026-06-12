# Research: sources/linux/drivers/acpi/cppc_acpi.c

## Purpose
Implements ACPI CPPC (Collaborative Processor Performance Control) support used by CPU performance drivers. It parses per-CPU `_CPC` and `_PSD` data, abstracts register access across PCC, system memory, system I/O, and FFH backends, exposes CPPC telemetry in sysfs, and exports performance-control APIs used by cpufreq and scheduler-related code.

## Important APIs/Data Structures
- `struct cppc_pcc_data`: per-PCC-subspace transport state including mailbox channel, timing limits, ownership state, batching state, locks, and wait queues.
- Per-CPU globals: `cpu_pcc_subspace_idx` and `cpc_desc_ptr`, the latter pointing to parsed `struct cpc_desc`.
- Probe/teardown: `acpi_cppc_processor_probe()` and `acpi_cppc_processor_exit()`.
- Register access core: `cpc_read()`, `cpc_write()`, `cppc_get_reg_val()`, `cppc_set_reg_val()`, plus PCC-specific wrappers.
- PCC transport helpers: `check_pcc_chan()`, `send_pcc_cmd()`, `register_pcc_channel()`.
- Exported capability/control APIs: `cppc_get_perf_caps()`, `cppc_get_perf_ctrs()`, `cppc_get_perf()`, `cppc_set_perf()`, `cppc_set_epp_perf()`, `cppc_set_epp()`, `cppc_set_auto_sel()`, `cppc_set_enable()`, `cppc_get_transition_latency()`, `cppc_perf_to_khz()`, `cppc_khz_to_perf()`, `acpi_get_psd_map()`, `acpi_cpc_valid()`.
- Sysfs: per-CPU `acpi_cppc` kobjects exposing performance capabilities and feedback counters.

## Control Flow
Per-CPU setup starts in `acpi_cppc_processor_probe()`. It refuses operation unless CPPC v2 is acknowledged by `_OSC` or the architecture advertises direct CPU support. It evaluates `_CPC`, validates revision and entry count, decodes each register entry, maps system-memory regions, validates system-I/O/FFH access, records the PCC subspace if used, and loads `_PSD` coordination data. If PCC is involved, it allocates/refcounts shared subspace state and registers a mailbox channel once per subspace. Finally it stores the `cpc_desc` per CPU and creates a `cpu*/acpi_cppc` sysfs node.

Normal register operations go through `cppc_get_reg_val()`/`cppc_set_reg_val()`, which detect unsupported registers and dispatch to PCC, system memory, system I/O, FFH, or generic ACPI memory access. System-memory writes use a per-CPU spinlock for read-modify-write masking. PCC-backed accesses layer mailbox ownership, turnaround-time throttling, MPAR limiting, and doorbell semantics on top.

The most performance-sensitive path is `cppc_set_perf()`. It uses a two-phase PCC algorithm: Phase I takes a read lock so many CPUs can batch writes in parallel into the shared PCC region; Phase II tries to promote one caller to a write lock to ring the doorbell exactly once for the batch. Other CPUs wait for the command counter to advance and read their final status from `write_cmd_status`.

Capability and counter reads such as `cppc_get_perf_caps()` and `cppc_get_perf_ctrs()` batch PCC refreshes by taking the subspace write lock once, issuing a single read command, then reading all needed registers locally. Utility functions convert performance units to kHz using optional CPPC frequency registers or a DMI-derived maximum frequency fallback.

## Dependencies
- ACPI CPPC definitions from `<acpi/cppc_acpi.h>`.
- PCC mailbox support (`pcc_mbox_request_channel()`, mailbox send/txdone flow) and shared PCCT transport semantics.
- CPU topology/per-CPU infrastructure, kobjects/sysfs, DMI, and architecture-provided FFH hooks.
- `_OSC` outcomes from ACPI bus core, especially `osc_sb_cppc2_support_acked` and `osc_cpc_flexible_adr_space_confirmed`.

## Integration Points
- Called from ACPI processor code to probe/tear down CPPC state for each CPU.
- Exports the public CPPC API consumed by cpufreq drivers and other scheduler/performance code.
- Publishes per-CPU CPPC telemetry in sysfs under each CPU device.
- Shares global `_OSC` capability negotiation with the ACPI bus core and transport with PCC mailbox infrastructure.

## Risks
- This code sits on a firmware- and transport-sensitive performance path; mistakes in PCC ownership or batching can corrupt shared command regions or stall performance updates.
- `_CPC` parsing is strict about revisions and entry shapes; firmware deviations can disable CPPC entirely for a CPU.
- System-memory writes depend on masked read-modify-write sequences; wrong bit-width or mapping assumptions would silently corrupt registers.
- Refcounting and teardown around shared PCC subspaces must stay correct across CPUs or channels may be freed while still referenced.
- Transition-latency and perf/frequency conversion logic fall back to heuristics when optional registers are missing, so consumers need to tolerate approximation.

## Test/Build Signals
- Built with ACPI CPPC support and activated only when CPU firmware exposes valid `_CPC`.
- Sysfs `acpi_cppc` nodes under CPU devices are a direct runtime signal that probe succeeded.
- Debug logs cover invalid `_CPC` layouts, unsupported address spaces, PCC failures, and transport timing issues.
- Functional tests should cover probe on PCC and non-PCC systems, concurrent `cppc_set_perf()` behavior, feedback-counter reads, EPP/autonomous-selection programming, and suspend/resume interactions in the consuming cpufreq driver stack.
