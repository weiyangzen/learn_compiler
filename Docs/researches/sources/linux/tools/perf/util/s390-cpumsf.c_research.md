# Research: sources/linux/tools/perf/util/s390-cpumsf.c

## Purpose
`s390-cpumsf.c` implements perf auxtrace support for the s390 CPU Measurement Sampling Facility. It initializes auxtrace processing from `PERF_RECORD_AUXTRACE_INFO`, queues AUXTRACE buffers, orders per-CPU queues by timestamps, decodes sampling-data blocks, synthesizes perf samples, handles lost-buffer errors, and optionally dumps raw auxiliary and counter data to files.

## Important APIs/data structures
Public functions are `s390_cpumsf_process_auxtrace_info` and, via the header, recording setup elsewhere. Internal `struct s390_cpumsf` owns the auxtrace callbacks, queues, heap, session, machine, PMU type, machine type, data-queued flag, and logging settings. `struct s390_cpumsf_queue` stores per-queue buffer state, CPU, and log files. Key internal functions include validation/dump helpers, `s390_cpumsf_make_event`, `get_trailer_time`, `s390_cpumsf_samples`, `s390_cpumsf_run_decoder`, queue setup/update/process helpers, and auxtrace callback implementations.

## Control flow
`s390_cpumsf_process_auxtrace_info` validates the info record, checks supported `--itrace` options, allocates state, reads logging config, initializes auxtrace queues, installs auxtrace callbacks into the session, and processes any index. `s390_cpumsf_process_auxtrace_event` adds incoming AUXTRACE records to queues and dumps data immediately when `dump_trace` is active.

During ordered event processing, `s390_cpumsf_process_event` handles raw counter diagnostic samples, truncated AUX records, and timestamp-driven queue processing. New queued data is inserted into the auxtrace heap. `s390_cpumsf_process_queues` repeatedly pops the earliest queue whose timestamp is below the current event timestamp, decodes enough data, then re-adds the queue with its next timestamp. `s390_cpumsf_samples` validates the buffer, compares page trailer timestamps with the target timestamp, emits synthesized `PERF_RECORD_SAMPLE` events from basic entries, skips diagnostic entries, and saves buffer progress when a later page must wait.

## Dependencies
The file depends on perf auxtrace queues/heaps, sessions, tools, evlists/evsels, machines, config, sample handling, endian helpers, s390 kernel format headers, and raw CPUM CF constants. It uses `perf_session__deliver_synth_event` to inject decoded samples.

## Integration points
It integrates with perf report's auxtrace dispatch through `session->auxtrace`. It also interacts with raw sample dumping for `PERF_EVENT_CPUM_CF_DIAG` and with ordered events to synchronize AUX data with normal perf records.

## Risks
Timestamp ordering is central: bad trailer time conversion or heap updates can misorder synthesized samples. Invalid descriptor sizes, missing TOD clock base, or old machine fallback errors stop or skip decoding. Logging writes continue after errors but may hide missing dumps. The decoder assumes no KVM support and uses the host machine. Endian and bitfield decoding must remain exact.

## Test/build signals
Signals include s390 auxtrace perf.data report tests, AUXTRACE_INFO initialization, ordered-event requirement checks, invalid/truncated AUX handling, synthesized sample delivery, dump-trace output, log file creation with `auxtrace.dumpdir`, and old machine descriptor-size fallback coverage.
