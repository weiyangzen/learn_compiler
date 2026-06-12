# Research: sources/linux/tools/power/x86/turbostat/turbostat.c

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_5c04d191dbbc_0001: lines 1-9442
- chunk_f51ac1e97360_0002: lines 9443-11720

## Synthesized Findings

### chunk_5c04d191dbbc_0001 lines 1-9442

# Chunk Research: chunk_5c04d191dbbc_0001

Source path: `sources/linux/tools/power/x86/turbostat/turbostat.c`  
Line range: 1-9442

## Scope

This chunk contains the front and middle of `turbostat.c`: global column definitions, platform feature tables, CPU/topology/counter data structures, MSR/perf/sysfs/PMT counter plumbing, the main sampling and formatting loop, power-management probes, CPUID processing, and the beginning of LLC/L2 perf initialization. The file continues after this chunk; `perf_l2_init()` is cut off at line 9442.

## APIs and Entry Points

- Column and BIC management:
  - `bic[]`, `enum bic_names`, `bic_enabled`, and `bic_present` define all built-in output columns and whether a column is requested and available.
  - `bic_groups_init()`, `bic_lookup()`, `bic_set_all()`, `bic_clear_bits()`, `bic_disable_msr_access()`, and `bic_disable_perf_access()` initialize, select, defer, or disable column sets.
  - `print_header()` emits enabled/present column headers, including dynamically added MSR, perf, and PMT counters.
- Platform detection and feature tables:
  - `struct platform_features`, `struct platform_data`, `turbostat_pdata[]`, `probe_platform_features()`, and `init_perf_model_support()` map CPUID family/model data to supported MSRs, RAPL domains, C-states, turbo ratio MSRs, perf cache events, TSC quirks, and vendor-specific behavior.
  - `process_cpuid()` identifies Intel/AMD/Hygon vendors, feature bits, invariant TSC, APERF/MPERF, DTS/PTM/HWP/EPB, hybrid support, CPUID.15/16 frequency data, and calls platform/perf-model lookup.
  - `counter_info_init()` mutates counter architecture tables after platform detection, swapping KNL/Atom MSRs and disabling MSR C1 entries when the platform lacks a dedicated C1 MSR.
- Counter acquisition APIs:
  - `get_msr_fd()`, `get_msr()`, `add_msr_counter()`, `get_msr_sum()`, and timer-driven `msr_sum_record()` provide direct MSR reads and long-running 32-bit RAPL wrap accumulation.
  - `perf_event_open()`, `open_perf_counter()`, `read_perf_type()`, `read_perf_config()`, `read_perf_scale()`, and `read_perf_rapl_unit()` wrap Linux perf syscalls and sysfs metadata parsing.
  - `get_smi_aperf_mperf()`, `get_cstate_counters()`, `get_rapl_counters()`, `get_perf_llc_stats()`, `get_perf_l2_stats()`, `perf_counter_info_read_values()`, and `pmt_read_counter()` populate per-thread/core/package snapshots.
  - `get_mp()` abstracts added MSR/sysfs counters, selecting direct MSR reads when `msr_num != 0` and sysfs file snapshots otherwise.
- Initialization/probing APIs:
  - `linux_perf_init()`, `linux_perf_init_hybrid_cpus()`, `msr_perf_init()`, `rapl_perf_init()`, `cstate_perf_init()`, `perf_llc_init()`, and the partially visible `perf_l2_init()` allocate descriptor arrays and open grouped perf counters when access and feature gates permit.
  - `probe_pm_features()` calls p-state, C-state, LPI, uncore, graphics, RAPL, and thermal probes and marks BIC presence based on detected hardware/sysfs/MSR access.
  - `probe_bclk()`, `probe_cst_limit()`, `probe_rapl()`, `probe_thermal()`, `probe_lpi()`, `probe_graphics()`, and `probe_intel_uncore_frequency()` discover runtime hardware capabilities and optional columns.
- Main sampling and output APIs:
  - `turbostat_loop()` drives interval mode with odd/even snapshots, restarts on topology/cgroup changes, delta computation, averaging, formatting, and output flushing.
  - `get_counters()`, `delta_cpu()`, `delta_thread()`, `delta_core()`, `delta_package()`, `compute_average()`, `format_all_counters()`, and `format_counters()` form the main measurement pipeline.
  - `for_all_cpus()` and `for_all_cpus_2()` iterate allowed CPUs in topology order, grouping SMT siblings after the first sibling of a core.

## Control Flow

The setup path starts with BIC initialization and command-line selection in code outside or later in the file, then `process_cpuid()` selects vendor/platform features and marks baseline columns such as IRQ, NMI, and TSC MHz as present. Power-management probes then mark optional BICs based on sysfs and MSR availability. Perf/MSR/cstate/RAPL initialization builds per-CPU or per-domain descriptor arrays according to both requested columns and detected feature support.

The periodic control flow in `turbostat_loop()` is:

1. Install SIGINT/SIGUSR1 handlers and try to raise process priority.
2. Snapshot `/proc` and sysfs side-channel counters, then collect the first `even` CPU counter snapshot.
3. Sleep or watch stdin for `q`/EOF.
4. Snapshot `/proc` and sysfs again, collect `odd`, compute `odd - even`, update platform deltas, compute the system average, format rows, and flush.
5. Repeat in the opposite direction (`even - odd`) until interrupted or `num_iterations` is reached.
6. Reinitialize buffers and perf/MSR state when CPU presence, effective cgroup CPUs, migration, or counter reads indicate a topology/configuration change.

Counter collection is layered by scope. `get_counters()` migrates onto the target CPU, captures timestamps and TSC locally, reads thread counters for every allowed CPU, then reads core counters only for first threads in a core, then reads package counters only for first cores in a package. This prevents duplicate per-core/per-package sampling while preserving per-thread rows.

Formatting follows the same hierarchy. `format_counters()` prints topology and thread values first, skips per-core data on non-first SMT siblings, and skips per-package data on non-first package cores. Summary rows use `average.*` and print placeholder topology fields.

## State and Data Model

- Global runtime flags include `debug`, `quiet`, `summary_only`, `dump_only`, `list_header_only`, `no_msr`, `no_perf`, `rapl_joules`, `has_*` CPUID/platform booleans, and output state (`outf`, `output_buffer`, `outp`).
- CPU topology is stored in `cpus[]` and `topo`, with CPU masks for present, possible, effective, allowed, affinity, optional user subset, and hybrid perf PMU CPU sets.
- Samples are double-buffered in `even` and `odd`, each with `thread_data`, `core_data`, and `pkg_data` arrays. `average` is reused for the computed summary row.
- `thread_data` carries timestamp/TSC/APERF/MPERF/C1/SMI/IRQ/NMI/instruction/cache counters, APIC IDs, CPU type, and added thread counters.
- `core_data` carries C3/C6/C7, module C6, core temperature, per-core RAPL, throttle count, and added core counters.
- `pkg_data` carries package C-states, LPI residency, extended C0 counters, graphics/SAM residency/frequencies, package/domain RAPL counters, package temperature, uncore MHz, die C6, and added package counters.
- `rapl_counter_info_perdomain`, `ccstate_counter_info`, and `msr_counter_info` store per-domain/per-CPU source selection: each logical counter can be `COUNTER_SOURCE_NONE`, `COUNTER_SOURCE_PERF`, or `COUNTER_SOURCE_MSR`.
- Dynamically added counters live in `sys.tp`, `sys.cp`, `sys.pp` for MSR/sysfs, `sys.perf_*` for perf, and `sys.pmt_*` for PMT. This chunk reads and formats them; parsing and creation continue later in the file.
- PMT state includes `pmt_mmios` mmap descriptors and linked `pmt_counter` lists whose domains point directly into mapped telemetry memory.

## Dependencies

- Kernel and libc headers: MSR macros from `MSRHEADER`, Intel VFM constants from `INTEL_FAMILY_HEADER`, `BUILD_BUG_HEADER`, Linux perf APIs, cpuid intrinsics, sched affinity, capabilities, signals, timers, and sysfs/procfs file APIs.
- Runtime device/filesystem dependencies:
  - MSR devices at `/dev/cpu/%d/msr` or Android-style `/dev/msr%d`.
  - `/proc/stat`, `/proc/interrupts`, `/proc/sys/kernel/perf_event_paranoid`.
  - CPU topology and cpuidle/cpufreq sysfs under `/sys/devices/system/cpu`.
  - perf event source metadata under `/sys/bus/event_source/devices`.
  - RAPL sysfs under `/sys/class/powercap`.
  - graphics residency/frequency sysfs under `/sys/class/drm` or legacy graphics paths.
  - PMT telemetry root `/sys/class/intel_pmt`.
- Privilege dependencies:
  - MSR access may require root or `CAP_SYS_RAWIO`.
  - perf counters may be blocked by perf paranoia or permissions.
  - scheduler priority changes may fail harmlessly.
- Later-file dependencies visible as declarations or calls:
  - `setup_all_buffers()`, `added_perf_counters_init()`, `pmt_init()`, `add_counter()`, and dynamic counter parsing/building are referenced here but implemented outside this chunk or beyond the inspected region.

## Risks and Edge Cases

- Many helpers terminate the process via `err()`/`errx()` on read or parse failures. This is appropriate for a command-line tool but creates abrupt exits for transient sysfs/perf/MSR failures.
- Several buffers use fixed path or name sizes (`PATH_BYTES`, `NAME_BYTES`, stack `char path[128]`/`[256]`), so new sysfs naming schemes or long user-provided counter names can truncate or fail.
- Global mutable state is extensive. Reinitialization frees and reallocates many arrays; any missed descriptor or stale pointer in later code can become a use-after-free or leak.
- `msr_sum_record()` uses `SIGEV_THREAD` timer callbacks that walk CPU counters while the main loop also reads counters. The code is designed for wrap accumulation but shares global `per_cpu_msr_sum` without explicit locking.
- RAPL and PMT conversion assumes valid unit/scale metadata and uses assertions for some invariants. Assertions can abort on unexpected kernel behavior or new hardware.
- `pmt_gen_value_mask()` shifts plain `1`, which is an `int`, for bit positions derived from PMT metadata. Widths near or above 32 may rely on implementation behavior unless the compiler promotes as intended; `msb == 63` is special-cased but intermediate widths remain sensitive.
- `initialize_cpu_set_from_sysfs()` returns without closing `fp` on the success path, leaking the file descriptor.
- `read_perf_rapl_unit()` does not initialize `unit_buffer` before calling `strcmp()` if `read_perf_counter_info()` fails.
- `set_node_data()` increments `cpu_count` for the initial CPU and again while scanning including the same CPU, which may overcount when deciding to break early.
- Some code paths mark BIC presence based on any CPU/domain success, while read-time code expects data arrays/descriptors for specific domains. Partially available hardware can produce skipped descriptors, zero data, or read failures depending on source type.
- The chunk ends mid-function inside `perf_l2_init()`, so risks for hybrid L2 event setup are incomplete here.

## Unresolved Cross-Chunk References

- `perf_l2_init()` continues after line 9442. The handling for e-core/l-core PMUs, final BIC presence updates, and cleanup behavior are unresolved in this chunk.
- Topology construction is only partially represented here. Functions such as `topology_probe()`, counter allocation, master CPU selection, and final setup are beyond the chunk boundary.
- Dynamic counter creation is only referenced. `add_counter()`, perf added counter construction, PMT parser, command-line `--add` parsing, and deferred show/hide consumption appear later.
- Program entry (`main()`), command-line parsing, one-shot command mode, and child process handling are outside this chunk, though this chunk provides most runtime machinery they call.
- The complete PMT initialization path is not present here. This chunk defines PMT structures/read helpers and references `pmt_init()`, but mmap/open/discovery details continue later.
- File-level behavior depends on later code deciding the order of `process_cpuid()`, `counter_info_init()`, `probe_pm_features()`, topology setup, and allocation. This chunk shows the callees and state effects but not the final orchestration.


### chunk_f51ac1e97360_0002 lines 9443-11720

# Chunk Research: chunk_f51ac1e97360_0002

Source path: `sources/linux/tools/power/x86/turbostat/turbostat.c`
Line range: 9443-11720

## Scope

This chunk covers the final startup and command-line half of `turbostat.c`: topology discovery, counter buffer allocation, access checks, user-added MSR/perf/PMT counter registration, PMT MMIO mapping, cpuidle synthetic counter probing, command-line parsing, resource-limit setup, and `main()`.

The chunk starts inside the tail of `perf_l2_init()` and ends at the closing brace of `main()`. The preceding lines contain the beginning of L2 perf setup and the later execution loop helpers used by `main()` are defined outside this chunk.

## APIs And Entry Points

- `dir_filter(const struct dirent *dirp)` filters `/dev/cpu` directory entries by numeric first character.
- `set_thread_siblings(struct cpu_topology *thiscpu)` allocates and fills per-CPU sibling sets from sysfs `thread_siblings_list`, assigns `ht_id` values, and records sibling CPU ids.
- `topology_probe(bool startup)` builds global CPU topology and CPU sets: present, possible, effective, allowed, and affinity sets; fills `cpus[]`; computes package, die, L3, node, module, core, and thread counts; and exposes topology-related BIC columns.
- Buffer setup helpers allocate runtime state: `allocate_counters_1()`, `allocate_counters()`, `init_counter()`, `initialize_counters()`, `allocate_output_buffer()`, `allocate_fd_percpu()`, `allocate_irq_buffers()`, `update_topo()`, `topology_update()`, and `setup_all_buffers()`.
- Startup checks include `set_master_cpu()`, `has_added_counters()`, `check_msr_access()`, `check_perf_access()`, and `perf_has_hybrid_devices()`.
- User-added perf counter initialization is handled by `added_perf_counters_init_()` and `added_perf_counters_init()`.
- PMT helpers include `parse_telem_info_file()`, `pmt_mmio_open()`, `pmt_mmio_find()`, `pmt_get_counter_pointer()`, `pmt_add_guid()`, `pmt_find_counter()`, `pmt_get_scope_root()`, `pmt_counter_add_domain()`, `pmt_add_counter()`, and `pmt_init()`.
- Runtime orchestration APIs include `turbostat_init()`, `affinitize_child()`, `fork_it()`, `get_and_dump_counters()`, `print_version()`, and `print_bootcmd()`.
- User counter registration is exposed through `find_msrp_by_name()`, `add_counter()`, `make_perf_counter_info()`, `add_perf_counter()`, `parse_add_command_msr()`, `starts_with()`, `pmt_parse_from_path()`, `parse_add_command_pmt()`, and `parse_add_command()`.
- Deferred cpuidle counter and command parsing helpers include `is_deferred_add()`, `is_deferred_skip()`, `verify_deferred_consumed()`, `probe_cpuidle_residency()`, `cpuidle_counter_wanted()`, `probe_cpuidle_counts()`, `parse_cpu_command()`, `cmdline()`, `set_rlimit()`, and `main()`.

## Control Flow

The startup path in `main()` first initializes BIC groups, attempts to move itself into the root cgroup by writing `0\n` to `/sys/fs/cgroup/cgroup.procs`, sets `outf` to `stderr`, parses the command line, optionally prints version and kernel command line, probes cpuidle synthetic counters, verifies deferred show/hide requests, raises `RLIMIT_NOFILE` when running as root, and calls `turbostat_init()`.

`turbostat_init()` performs the main initialization sequence: `setup_all_buffers(true)`, `set_master_cpu()`, MSR and perf access checks, CPUID/platform feature discovery, built-in counter metadata setup, MSR/perf/RAPL/C-state/LLC/L2 perf initialization, user-added perf counter opening, PMT setup, CPU-type sampling, and final IPC/TSC-related BIC enablement.

After initialization, `main()` records MSR sums unless `--no-msr` is active, then chooses exactly one execution mode: dump counters and exit, list headers and exit, run a child command through `fork_it()`, or enter `turbostat_loop()` for continuous sampling.

`fork_it()` snapshots proc/sysfs state, reads initial counters into `EVEN_COUNTERS`, forks and runs the requested command with child affinity broadened to `cpu_possible_set` when possible, waits for the child, reads final counters into `ODD_COUNTERS`, computes deltas/averages, formats output, prints elapsed time, flushes stderr, and returns the child exit status.

Command-line parsing is two-pass. The first `getopt_long_only()` pass recognizes `--no-msr` and `--no-perf` before any `--add` processing. The second pass handles `--add`, `--cpu`, dump/debug/enable/hide/show/list/interval/output/quiet/summary/TCC/version options and leaves trailing argv entries for `fork_it()`.

`parse_add_command()` dispatches to PMT parsing when the option starts with `pmt`; otherwise it uses MSR/sysfs/perf parsing. The MSR path tokenizes the original option string in-place on commas, recognizes counter source, width, scope, type, and format, synthesizes a column name when omitted, then calls `add_perf_counter()` or `add_counter()`. The PMT path parses named fields like `name=`, `type=`, `domain=`, `format=`, `offset=`, `lsb=`, `msb=`, `guid=`, `seq=`, or `path=`, validates required fields, optionally resolves a direct sysfs path to GUID and sequence, then calls `pmt_add_counter()`.

PMT initialization maps sysfs telemetry files under `SYSFS_TELEM_PATH` by GUID. `pmt_mmio_open()` iterates sorted telemetry directories, reads `guid`, `size`, and `offset`, mmaps `telem`, and chains `struct pmt_mmio` records in sysfs order so `seq=` selects a stable occurrence. `pmt_add_counter()` validates bit ranges and offsets, creates or reuses a named `struct pmt_counter` in the scope-specific PMT list, rejects conflicting metadata for reused names, and stores per-domain pointers into the mapped MMIO.

Cpuidle probing is deliberately late enough to know `master_cpu` only by global default usage assumptions: `main()` calls `probe_cpuidle_residency()` and `probe_cpuidle_counts()` before `turbostat_init()`, while `master_cpu` is still its global initial value unless set elsewhere outside the chunk. These functions inspect `/sys/devices/system/cpu/cpu%d/cpuidle/state*/name`, derive display names, consult BIC/deferred add/skip state, and register sysfs counters via `add_counter()`.

## State And Data Effects

- Allocates and assigns global CPU topology state: `cpus`, `cpu_present_set`, `cpu_possible_set`, `cpu_effective_set`, `cpu_allowed_set`, `cpu_affinity_set`, and size fields.
- Updates `topo` fields including `num_cpus`, `max_cpu_num`, `max_core_id`, `max_die_id`, `max_l3_id`, `max_node_num`, `min_module_id`, `max_module_id`, `num_die`, `num_packages`, `cores_per_pkg`, `threads_per_core`, `allowed_cpus`, `allowed_cores`, and `allowed_packages`.
- Calls `sched_setaffinity()` during topology setup to restrict turbostat to the allowed CPU set; `affinitize_child()` later attempts to broaden child affinity.
- Allocates counter storage for `average`, `even`, and `odd`; initializes per-thread `cpu_id` fields and first CPU markers for cores and packages.
- Allocates output, IRQ, NMI, MSR fd, perf fd, and user-added perf domain fd buffers.
- Mutates global BIC masks and flags: `BIC_PRESENT()`, `bic_disable_msr_access()`, `bic_disable_perf_access()`, `CLR_BIC()`, `bic_lookup()`, `bic_set_all()`, `bic_clear_bits()`, `dump_only`, `list_header_only`, `quiet`, `summary_only`, `shown`, `debug`, `rapl_joules`, `force_load`, `no_msr`, and `no_perf`.
- Builds linked lists for user-added counters: `sys.tp`, `sys.cp`, `sys.pp`, `sys.perf_tp`, `sys.perf_cp`, `sys.perf_pp`, `sys.pmt_tp`, `sys.pmt_cp`, and `sys.pmt_pp`.
- Tracks deferred counter requests by mutating `deferred_add_consumed` and `deferred_skip_consumed`.
- Opens files and descriptors in sysfs, procfs, perf events, PMT telemetry files, command output files, and possibly `/sys/fs/cgroup/cgroup.procs`.
- Maps PMT telemetry files with `mmap()` and stores raw mapped pointers for later counter reads.

## Dependencies

- Topology setup depends on helpers and globals defined earlier: `set_max_cpu_num()`, `for_all_proc_cpus()`, `count_cpus()`, `mark_cpu_present()`, `initialize_cpu_set_from_sysfs()`, `update_effective_set()`, `clear_ht_id()`, `set_cpu_hybrid_type()`, `get_package_id()`, `get_die_id()`, `get_l3_id()`, `get_physical_node_id()`, `get_module_id()`, `get_core_id()`, `set_node_data()`, CPU set macros, `cpu_is_not_present()`, and `cpu_is_not_allowed()`.
- Counter traversal and formatting depend on `for_all_cpus()`, `for_all_cpus_2()`, `get_counters()`, `dump_counters()`, `delta_cpu()`, `delta_platform()`, `compute_average()`, `format_all_counters()`, `print_header()`, `flush_output_stdout()`, and `flush_output_stderr()`.
- Perf setup depends on `read_perf_type()`, `read_perf_config()`, `read_perf_scale()`, `open_perf_counter()`, `cpu_to_domain()`, perf PMU type discovery, and perf access checks such as `has_perf_instr_count_access()` and `has_perf_llc_access()`.
- PMT code depends on constants and helpers outside this chunk: `SYSFS_TELEM_PATH`, PMT GUID/offset/bit constants, `ROUND_UP_TO_PAGE_SIZE`, `pmt_diriter_*`, `pmt_counter_resize()`, `struct pmt_mmio`, `struct pmt_counter`, and PMT data type definitions.
- Command-line option handling depends on GNU-style `getopt_long_only()`, global option strings, `help()`, `fopen_or_die()`, `print_version()`, `parse_cpu_str()`, `bic_lookup()`, and global option state.
- User-added MSR/sysfs counters depend on `struct msr_counter`, `struct sysfs_path`, `MAX_ADDED_*` limits, `NAME_BYTES`, `PATH_BYTES`, and read/format logic in earlier chunks.
- The final runtime mode depends on `msr_sum_record()` and `turbostat_loop()` defined outside this line range.

## Risks And Invariants

- `topology_probe()` reallocates global topology and CPU sets without visible cleanup in this chunk. If called repeatedly during runtime reinitialization, ownership and freeing behavior must be checked in other chunks.
- Several allocations are fatal via `err()`/`errx()`, but `added_perf_counters_init_()` allocates `domain_visited` without checking for NULL before `memset()`.
- `set_thread_siblings()` writes `cpus[cpu].ht_sibling_cpu_id[ht_id]` for every sibling discovered; this assumes sysfs sibling count cannot exceed the fixed array size implied by `MAX_HT_ID`.
- `topology_probe()` loops to `CPU_SUBSET_MAXCPUS` when building `cpu_allowed_set`, but the allocated CPU sets are sized from `topo.max_cpu_num + 1`. This relies on `CPU_SUBSET_MAXCPUS` not exceeding the effective allocated set in a way that makes `CPU_SET_S()` unsafe.
- `sched_setaffinity()` in `topology_probe()` is not checked for failure, so later logic may believe the process is constrained when the kernel rejected the request.
- `parse_add_command_msr()` mutates `optarg` in-place by replacing commas with NUL bytes. This is compatible with current parsing but means the original command text is not preserved after parsing.
- `parse_add_command_msr()` treats `msr_num == 0` as absent unless a sysfs path or perf event is supplied, so a real request for MSR 0 cannot be represented through this path.
- `add_counter()` increments `sys.added_*_counters` before allocating a new counter and does not decrement on later failures; duplicate counters bypass the limit but can accumulate multiple sysfs paths under the same named counter.
- `pmt_mmio_open()` has a `goto loop_cleanup_and_break` path that calls `close(fd_pmt)` even when `openat(..., "telem")` failed and `fd_pmt` may not have been initialized in the current iteration.
- PMT mapped regions are never unmapped in this chunk, and the linked list insertion uses both `new_pmt->next = pmt_mmios` and later `last->next = new_pmt`, which requires careful cross-checking with intended list ordering and previous global list preservation.
- `pmt_add_guid()` advances by `seq` through the global linked list without checking that subsequent nodes have the same GUID, relying on `pmt_mmio_open()` returning a contiguous list for one GUID and existing global list ordering.
- `pmt_parse_from_path()` continues after some per-entry parse/stat failures without closing `fd_telem_dir`, which can leak descriptors during malformed telemetry directory scans.
- `parse_add_command_pmt()` leaves several unsigned locals uninitialized until their `has_*` flags are validated; the checks protect normal use, but error-message paths that print `guid` with `direct_path && has_guid` rely on parsed state.
- `cmdline()` sets `errno = 0` after `strtoul()` for `-n` and `-N`, so conversion errors that set `errno` before assignment are not detected. Only zero values are reliably rejected.
- `probe_cpuidle_residency()` declares and updates `min_state`/`max_state` but does not use them after the loop.
- `probe_cpuidle_counts()` initializes `max_state` to 0 and `min_state` to 1024 but never updates either, so chunk-local logic appears to suppress `below` for state 0 rather than for the deepest state and never suppresses `above` for the shallowest discovered state. This may be intentional only if another chunk changes assumptions, but no such update is visible here.
- `main()` moves the process to the root cgroup opportunistically and ignores open failure, but prints only write failure. This affects cgroup CPU effective set behavior later in topology probing.

## Unresolved Cross-Chunk References

- Lines 9401-9442 contain the start of `perf_l2_init()`. This chunk starts at the failure path for P-core L2 hit counter opening, so the setup conditions, non-hybrid path, and first P-core open are outside the requested range.
- The structures and constants for CPU topology, counter storage, BIC names, PMT GUIDs, PMT bit extraction, perf PMU types, and command-line deferred lists are defined before this chunk.
- The functions that actually read and format the user-added MSR, perf, sysfs, and PMT counters are outside this range; this chunk mostly registers and opens those sources.
- `pmt_diriter_*` and `pmt_counter_resize()` are defined earlier and are necessary to validate PMT directory ordering, resize semantics, and cleanup behavior.
- `turbostat_loop()`, `msr_sum_record()`, `get_counters()`, `delta_platform()`, `compute_average()`, and output flushing are external to this range but form the runtime path selected by `main()`.
- It is not visible in this chunk whether global allocations from topology and PMT setup are released during program exit or runtime reinitialization.
- It is not visible whether the cpuidle `min_state`/`max_state` behavior in `probe_cpuidle_counts()` is corrected elsewhere or is a local bug in this version.

