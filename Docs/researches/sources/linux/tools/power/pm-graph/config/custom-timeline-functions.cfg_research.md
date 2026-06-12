# Research: sources/linux/tools/power/pm-graph/config/custom-timeline-functions.cfg

## Purpose
This sleepgraph configuration demonstrates overriding default timeline and device timeline functions with custom kprobe entries for x86_64 suspend/resume analysis.

## Important APIs/Data Structures
The `[Settings]` section configures mode `mem`, rtc wakeup, dev timeline enabled, callgraph disabled, minimum lengths, output naming, and both timeline override flags. Sections `[timeline_functions_x86_64]` and `[dev_timeline_functions_x86_64]` list kprobe function entries with optional display formats, arguments, and colors.

## Control Flow
There is no executable flow in the file. The sleepgraph config parser reads settings, disables internal default timeline/dev entries because the override flags are true, then registers only the listed kprobe functions for timeline visualization.

## Dependencies
It depends on sleepgraph config parsing, x86_64 kprobe argument syntax, kernel symbols being present, and ftrace/kprobe support.

## Integration Points
Users run it via `sleepgraph.py -config`. It is installed as a pm-graph config file by packaging only if included in install rules; this specific file is present in source but not listed in the Makefile install target shown.

## Risks
Architecture-specific register expressions such as `%di` and `%si` are x86_64-specific. Enabling override flags can produce sparse timelines if symbols are unavailable. Function names tied to drivers such as i915 or ATA may not exist on all kernels.

## Test/Build Signals
A validation run should confirm all listed symbols can be registered as kprobes on the target kernel. Generated timelines should show custom CPU, PM, delay, ATA, ACPI, ext4, and i915 entries without default timeline functions.
