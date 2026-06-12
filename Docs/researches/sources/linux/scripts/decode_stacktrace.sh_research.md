# Research: sources/linux/scripts/decode_stacktrace.sh

## Purpose
This Bash script decodes Linux stack traces by translating kernel symbols and offsets into source file and line information. It can also decode `Code:` bytes through `decodecode` and can locate debug files by kernel release or debuginfod.

## Important APIs/Data Structures
Important functions are `find_module()`, `parse_symbol()`, `debuginfod_get_vmlinux()`, `decode_code()`, and `handle_line()`. Associative caches `cache` and `modcache` store symbol base addresses, decoded locations, and module object paths when Bash supports associative arrays.

## Control Flow
The script parses `-R`, `-r <release>`, vmlinux, base path, and module path arguments. It chooses binutils names from `LLVM` or `CROSS_COMPILE`, discovers optional demanglers and debuginfod, then reads stdin line by line. Lines containing symbols or bracketed addresses are tokenized, module context is identified, `nm` finds symbol bases, arithmetic computes addresses, `addr2line` resolves source locations, and output preserves original spacing where possible.

## Dependencies
It depends on Bash, `readelf`, `addr2line`, `nm`, `gdb`, `find`, `awk`, `sed`, optional `debuginfod-find`, optional `llvm-cxxfilt` or `c++filt`, and sibling script `decodecode`.

## Integration Points
Developers use it on kernel oops, panic, and stack trace logs. It integrates with release-installed debug files under `/usr/lib/debug` and `/lib/modules`, module build IDs, Rust symbol demangling, and `scripts/decodecode` for disassembling trapping instruction bytes.

## Risks
The parser is tailored to common kernel trace formats and can mis-handle unusual whitespace or symbol annotations. Automatic base-path detection depends on resolving `kernel_init`. Missing debug info, stripped modules, or stale `System.map`-like symbol data degrade output silently or with warnings. The script shells through many external tools and path values must be valid.

## Test/Build Signals
Good signals are decoded `function (file:line)` output, module warnings when debug info is absent, correct handling of `-R`, and decoded `Code:` sections. Tests should include built-in symbols, module symbols with build IDs, Rust symbols, inline frames, and debuginfod-only operation.
