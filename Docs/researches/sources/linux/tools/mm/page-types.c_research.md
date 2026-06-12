# Research: sources/linux/tools/mm/page-types.c

## Purpose
`page-types.c` is a diagnostic and action tool for inspecting Linux page flags from `/proc/kpageflags`, `/proc/kpagecount`, `/proc/kpagecgroup`, process pagemaps, and file page cache mappings. It can list pages, summarize flag combinations, filter by flags/cgroup/address, mark pages idle, and inject or clear hwpoison.

## Important APIs/Data Structures
The core data is `page_flag_names[]`, the option globals (`opt_raw`, `opt_list`, `opt_pid`, `opt_file`, `opt_cgroup`, `opt_mask`, `opt_bits`), VMA arrays (`pg_start`, `pg_end`), and summary hash arrays (`nr_pages`, `page_flags`). Important helpers include `do_u64_read()`, `kpageflags_read()`, `pagemap_read()`, `expand_overloaded_flags()`, `bit_mask_ok()`, `add_page()`, and the walkers `walk_pfn()`, `walk_vma()`, `walk_task()`, and `walk_page_cache()`.

## Control Flow
`main()` parses options with `getopt_long`, opens optional proc/sysfs/debugfs files, prints list headers, then chooses `walk_page_cache()` for `--file` or `walk_addr_ranges()` for PFN/process scans. Page walkers read pagemap/kpage records in batches, expand or hide overloaded flags, apply bit and cgroup filters, perform optional actions, emit list rows, and aggregate summaries. File-cache walking uses `mmap`, `mincore`, `madvise`, and a SIGBUS handler to populate and inspect cached pages safely.

## Dependencies
It depends on Linux procfs interfaces `/proc/kpageflags`, `/proc/kpagecount`, `/proc/kpagecgroup`, `/proc/<pid>/pagemap`, `/proc/<pid>/maps`, sysfs page idle bitmap, debugfs hwpoison files, uapi page-flag headers, and `api/fs/fs.h` for `debugfs__mount()`. It uses POSIX/Linux APIs including `pread`, `pwrite`, `mmap`, `mincore`, `nftw`, `sigaction`, and `getopt_long`.

## Integration Points
The tool is built by `tools/mm/Makefile` and is intended for kernel memory debugging workflows. It translates kernel page-flag ABI bits into symbolic names and can correlate PFNs with process or file offsets.

## Risks
Several modes require elevated privileges and can mutate kernel state: `--mark-idle`, `--hwpoison`, and `--unpoison`. Kernel ABI changes can break flag interpretation. Fixed-size arrays cap address ranges, VMAs, filters, and summary hash slots. File-cache walking touches mapped file pages and handles SIGBUS, but unusual files can still produce partial diagnostics.

## Test/Build Signals
Build signal is `make -C tools/mm page-types`. Runtime smoke tests include `./page-types -d anon,dirty`, `./page-types -a 0+1 -l -N` as root, and `./page-types --file <regular-file> -l -N`. Mutating options should be tested only on disposable systems.
