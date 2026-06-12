# Research: sources/linux/tools/mm/slabinfo.c

## Purpose
`slabinfo.c` reports and optionally modifies SLUB slab cache state through sysfs and debugfs. It can list slab caches, aliases, NUMA distribution, tracking traces, operations, totals, extended sorted summaries, validation, shrinking, and debug flag changes.

## Important APIs/Data Structures
`struct slabinfo` stores per-cache attributes read from `/sys/kernel/slab` or `/sys/slab`; `struct aliasinfo` links symlink aliases to target caches. Global option flags drive reporting and mutation. Key helpers include `read_slab_dir()`, `get_obj()`, `set_obj()`, `decode_numa_list()`, `slabcache()`, `report()`, `totals()`, `sort_slabs()`, `link_slabs()`, `rename_slabs()`, and `slab_debug()`.

## Control Flow
`main()` parses options, compiles an optional regex filter, reads slab directories and aliases, then chooses alias output, extended totals, totals, or sorted per-cache output. `read_slab_dir()` changes into the slab sysfs directory and populates arrays by reading cache attributes. Output paths link aliases, optionally rename internal `:` slab names, sort caches by name/size/activity/loss/partial count, and dispatch to the selected action for each cache.

## Dependencies
It depends on SLUB sysfs at `/sys/kernel/slab` or `/sys/slab`, optional debugfs slab trace files under `/sys/kernel/debug/slab`, POSIX directory APIs, regex, and libc I/O. Some operations require superuser permissions.

## Integration Points
The tool is built by `tools/mm/Makefile` and feeds `slabinfo-gnuplot.sh` through `-X` output. It is a user-space companion to SLUB debug and accounting sysfs attributes.

## Risks
Options `--validate`, `--shrink`, and `--debug` write to sysfs and can affect kernel allocator behavior. Fixed limits (`MAX_SLABS`, `MAX_ALIASES`, `MAX_NODES`) can fail on extreme systems. The code changes current working directory during scanning, so relative-path assumptions after invocation would be unsafe if this were reused.

## Test/Build Signals
Build signal is `make -C tools/mm slabinfo`. Runtime smoke tests are `./slabinfo -l`, `./slabinfo -T`, and `./slabinfo -X` on a SLUB system; mutating options should be tested only with explicit administrative intent.
