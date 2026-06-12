# Research: sources/linux/tools/power/pm-graph/config/cgskip.txt

## Purpose
This file is the default callgraph function skip list for pm-graph/sleepgraph. It reduces generated callgraph HTML size by treating common low-level functions as leaf calls.

## Important APIs/Data Structures
The data structure is a plain newline-separated list of kernel function names, with comments grouped by function category. Entries include scheduling/timing functions, console calls, memory allocation/free helpers, PCI reads, and debugfs/sysfs setup helpers.

## Control Flow
There is no executable control flow. The sleepgraph tooling reads this file when present in the config folder unless disabled with `-cgskip off`, then uses the names to collapse or omit nested callgraph expansion beneath matching functions.

## Dependencies
It depends on the pm-graph parser accepting comment lines and symbol-name lines. The usefulness of each entry depends on kernel symbol names matching the current kernel.

## Integration Points
Installed by the pm-graph Makefile and referenced by bootgraph/sleepgraph callgraph options. `bootgraph.py` resolves it through `sysvals.configFile('cgskip.txt')` when callgraph mode is enabled.

## Risks
Skipping too much can hide useful latency sources; skipping too little can create very large HTML files. Kernel function renames make entries stale. Duplicate entries such as `debugfs_create_dir` are harmless but indicate manual maintenance.

## Test/Build Signals
Callgraph-mode runs should report the skip file in verbose output and produce smaller HTML. Validate that `-cgskip off` disables this behavior and that missing files are reported clearly.
