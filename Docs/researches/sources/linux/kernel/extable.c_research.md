# Research: sources/linux/kernel/extable.c

## Purpose
This file manages built-in kernel exception-table lookup and helper checks for whether addresses or function pointers refer to kernel executable text. It also owns `text_mutex`, the global mutex used to serialize dynamic kernel text modification.

## Important APIs and Data Structures
Important symbols include `text_mutex`, `main_extable_sort_needed`, `sort_main_extable()`, `search_kernel_exception_table()`, `search_exception_tables()`, `core_kernel_text()`, `__kernel_text_address()`, `kernel_text_address()`, optional function descriptor dereference helpers, and `func_ptr_is_kernel_text()`. The built-in exception table is bounded by `__start___ex_table` and `__stop___ex_table`.

## Control Flow
Boot-time code calls `sort_main_extable()` if build tools did not already sort the table. Exception lookup searches the built-in table first, then module exception tables, then BPF exception tables. Text-address checks first test core kernel text and live init text, then module text, ftrace trampolines, kprobe slots, and BPF text while temporarily entering an NMI-like context if RCU is not watching.

## Dependencies
The file depends on exception-table search/sort helpers, module extable and text lookup, BPF extable/text lookup, ftrace trampoline detection, kprobe slot detection, RCU/context tracking, architecture section markers, and optional function-descriptor support.

## Integration Points
Fault handling integrates through `search_exception_tables()` to find fixups. Stack tracing, unwinding, kallsyms-style validation, and text patching users integrate through kernel-text predicates and `text_mutex`. Architectures with function descriptors integrate through `dereference_function_descriptor()` before testing function-pointer text membership.

## Risks
Address classification can happen from fragile contexts such as stack dumps while RCU is not watching, so the context-tracking enter/exit pairing is important. Init text remains accepted by `__kernel_text_address()` for saved traces even after other checks, which is intentional but can surprise callers expecting only currently executable core text. `text_mutex` is deliberately not exported because arbitrary module text patching is risky.

## Test and Build Signals
Build signals include correct linker symbols for `__ex_table`, optional descriptor section symbols, and availability of module/BPF/kprobe/ftrace helpers. Runtime signals include sorted exception tables, successful fixup lookup for known faulting ranges, and accurate text classification for core kernel, module, BPF, ftrace, and kprobe addresses.
