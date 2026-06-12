# Research: sources/linux/tools/perf/tests/shell/test_arm_coresight_disasm.sh

## Purpose
CoreSight disassembly test that records trace and runs the ARM CS Python disassembler helper. The script is part of the perf shell-test surface and is expected to return success, failure, or skip status in the convention used by `tests-scripts.c`.
The in-file description is: "Check Arm CoreSight disassembly script completes without errors (exclusive)".

## Important APIs/Data Structures
- Shell functions: `skip_if_no_cs_etm_event`, `cleanup_files`.
- Important shell state includes `glb_err`, `perfdata_dir`, `perfdata`, `file`, `script_path`, `sep`, `branch_search` for temporary files, workload names, feature flags, or accumulated error status.
- Perf subcommands exercised include `list`, `record`, `script`.
- External utilities used for assertions or setup include `grep`, `python`, `file`, `mktemp`.

## Control Flow
- performs early skip checks for missing hardware, kernel support, permissions, symbols, or language bindings; runs the main checks in this order: `skip_if_no_cs_etm_event`; installs trap-based cleanup for normal exits and interrupted runs; creates temporary files or directories and removes them during cleanup.
- Representative skip/failure gates include: `skip_if_no_cs_etm_event() {`; `return 2`; `skip_if_no_cs_etm_event || exit 2`.

## Dependencies
- a runnable `perf` binary with the exercised subcommands; ARM-specific PMU or trace hardware when the script is not skipped; Python scripting support in perf and an available Python interpreter; standard Unix tools used by the assertions.

## Integration Points
- Discovered by the perf shell test harness when executable under `tools/perf/tests/shell`; exit code `2` is interpreted as skip and other non-zero exits as failure.
- Produces temporary perf data or textual output that is immediately consumed by `perf report`, `perf script`, `perf stat report`, or grep/awk validators.
- Connects shell coverage to scripts under `tools/perf/scripts` rather than only the core perf binary.

## Risks
- feature detection can accidentally hide regressions if a required capability is reported as unavailable; interrupted runs can leave perf data, probes, cgroups, or generated helper files behind if cleanup misses a path; string-based assertions may be brittle when perf output wording or column layout changes; hardware-specific expectations can fail across PMU generations even when the command is otherwise valid.

## Test/Build Signals
- skip is signaled with status `2` when prerequisites are unavailable; success requires the script to exit `0` after its perf output checks pass; failure is usually recorded through a non-zero `err`/`ret` variable or direct command failure under `set -e`; the strongest signal is round-tripping collected perf data into another perf command and matching expected output.
