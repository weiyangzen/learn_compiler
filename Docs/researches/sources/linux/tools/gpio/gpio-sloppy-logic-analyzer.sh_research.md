# Research: sources/linux/tools/gpio/gpio-sloppy-logic-analyzer.sh

## Purpose

`gpio-sloppy-logic-analyzer.sh` is a helper script for the kernel GPIO sloppy logic analyzer debugfs interface. It configures sampling, optional triggers, CPU isolation, and packages captured samples into a Sigrok `.sr` archive.

## Important APIs and Data Structures

- Key parameters: sample frequency, number of samples or duration, output directory, debugfs root, instance name, trigger string, and CPU selection.
- `parse_si()` accepts SI-like numeric fragments such as `1M500K`.
- `init_cpu()` creates/uses a cpuset, adjusts IRQ/workqueue masks, moves tasks, suppresses RCU stall warnings, and sets CPU governor to performance when possible.
- `parse_triggerdat()` converts trigger expressions into binary mask/value pairs for the debugfs `trigger` file.
- `do_capture()` writes `capture`, copies `sample_data`/`meta_data`, creates Sigrok metadata, and zips the result.

## Control Flow

The script parses options with `getopt`, verifies required commands, finds or mounts cpuset support, locates the logic analyzer debugfs root and instance, optionally lists instances, isolates a CPU if needed, writes delay and buffer-size settings, writes trigger data when requested, then starts `do_capture()` in the background on the isolated CPU mask.

## Dependencies

It depends on root-level access to debugfs, cpuset cgroups, `/proc/irq`, task affinity via `taskset`, `zip`, shell utilities, and the kernel sloppy logic analyzer debugfs files under `/sys/kernel/debug/gpio-sloppy-logic-analyzer` by default.

## Integration Points

The script bridges the debugfs kernel module interface with PulseView/Sigrok by producing `.sr` archives. It also interacts with system CPU affinity and interrupt routing to improve sampling reliability.

## Risks

The script changes global CPU/IRQ/workqueue affinity and RCU stall suppression and does not restore all settings afterward. Trigger parsing uses shell arithmetic and printf escape generation, so malformed input can fail late. Background capture means the command can return before the output file exists.

## Test and Build Signals

There is no compile step. Test signals include successful `--list-instances`, a setup line naming samples/frequency/trigger/CPU, a created `.sr` zip in the output directory, and a reported maximum sample frequency from `delay_ns_acquisition`.
