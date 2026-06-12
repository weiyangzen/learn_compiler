# Research: sources/libunwind/scripts/kernel-files.txt

## Purpose
This manifest maps specific libunwind IA-64 source files into their Linux kernel unwind-tree destinations. It is documentation-plus-data for synchronization tooling rather than executable runtime code.

## Important APIs/Data Structures
- Each line pairs a `$udir/...` source path with a `$kdir/...` kernel destination path.
- The data structure is a plain two-column mapping list covering IA-64 sources and a few shared `mi/` files.

## Control Flow
There is no runtime control flow. Consumers read the file line by line and use each pair as a copy or comparison rule when exporting libunwind code into the kernel tree.

## Dependencies
- Depends on external tooling or scripts to interpret `$udir` and `$kdir`.
- Conceptually depends on the listed source files continuing to exist at the mapped paths.

## Integration Points
- The file ties the standalone libunwind source tree to the kernel unwind copy process for IA-64.
- It is not involved in ARM or AArch64 builds in this subset.

## Risks
- The mapping is static and easy to let drift as source trees move or filenames change.
- Because it is plain text without validation logic, mistakes surface only when a sync tool copies the wrong file or misses one.
- The listed source is 19 lines long, so review effort should be scaled to a relatively small implementation surface.

## Test/Build Signals
This file has no build logic and no embedded tests. The only meaningful signal is whether synchronization workflows still find the expected source and destination paths.
