# Research: sources/linux/tools/perf/util/addr2line.c

## Purpose

Maintains a persistent `addr2line` subprocess per DSO to resolve instruction addresses to file/line and optional inline stacks.

## Important APIs/Data Structures

Public APIs are `cmd__addr2line` and `dso__free_a2l`. Internals use `struct child_process`, `struct io`, `enum cmd_a2l_style` for GNU/LLVM detection, `struct inline_node`, `struct symbol`, and `struct dso` storage for the cached subprocess.

## Control Flow

On first use, `cmd__addr2line` checks debug-line availability, starts addr2line with `-a -i -f`, configures output style by sending a sentinel, then sends the requested address followed by a sentinel. It reads the first record for file/line, optionally appends inline records up to `MAX_INLINE_NEST`, and drains until the sentinel. EOF causes subprocess cleanup. `dso__free_a2l` kills and clears the cached process.

## Dependencies

Depends on perf DSO/symbol/srcline/debug configuration, `api/io`, child-process helpers, signals, and zalloc. It honors `symbol_conf.addr2line_path`, timeout, and warning-disable settings.

## Integration Points

Used by source-line resolution and annotation code that need addr-to-file/line mapping. Inline records are converted to perf inline symbols and srclines.

## Risks

Parsing external tool output is style-sensitive; GNU and LLVM sentinels differ. The code ignores SIGPIPE process-wide after configuring addr2line. Timeouts/EOF and subprocess cleanup must avoid stale DSO pointers. There are suspicious duplicated frees/condition logic in this snapshot, so changes need careful validation.

## Test/Build Signals

Test with GNU binutils addr2line and llvm-addr2line, with/without debug_line, address zero, inline stacks, timeout, broken executable path, and DSO cleanup.
