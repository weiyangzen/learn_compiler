# Research: sources/llvm-project/lldb/examples/python/diagnose_unwind.py

## Purpose
This file implements `diagnose-unwind`, an LLDB command that collects evidence for incorrect or incomplete stack unwinding. It prints LLDB's current unwind, performs a simple frame-pointer walk, lists modules seen, disassembles relevant PCs, and shows unwind metadata for those addresses.

## Important APIs/Data Structures
`backtrace_print_frame(target, frame_num, addr, fp)` resolves a load address to module/symbol context and prints PC, frame pointer, module UUID/name, and symbol offset. `simple_backtrace(exe_ctx)` follows the frame-pointer chain manually and returns modules and PCs it encountered. `print_stack_frame(process, fp)` dumps words around a frame pointer.

`diagnose_unwind` is the command body. `create_diagnose_unwind_options` provides an `optparse` parser, currently with no extra options.

## Control Flow
The command parses arguments, validates target/process/thread, prints LLDB version, OS plugin setting, and register context, then iterates LLDB's non-inlined frames. It calls `simple_backtrace` to compare against a frame-chain walk. It de-duplicates modules by filename and invokes `image list`. Finally it disassembles addresses from both walks and runs `image show-unwind` for each frame/extra address.

## Dependencies
The script uses LLDB APIs for frames, registers, symbol resolution, process memory reads, and command execution. It also uses `re`, `shlex`, and `optparse`. The simple walk is architecture-aware only for x86_64, i386, and arm frame-chain layouts, with an arm fallback to register `r7`.

## Integration Points
`__lldb_init_module` registers `diagnose-unwind`. The command expects an active process and selected thread. It integrates with LLDB's command interpreter for settings, register read, disassembly, module listing, and unwind-info display rather than directly formatting every part through SB APIs.

## Risks
The call `(module_list, address_list) = simple_backtrace(debugger)` appears to pass the debugger where `simple_backtrace` expects an execution context with `target`, `process`, and `thread`, which is a likely runtime bug unless LLDB's debugger object happens to expose compatible properties. Version parsing assumes a matching LLDB version regex and can fail if the version string is unexpected. Manual frame-pointer walking only works when frame pointers are preserved and memory is readable. Output is large and command-side effects include selecting frame zero.

## Test/Build Signals
There are no automated tests. Manual validation requires importing into LLDB during a stopped process and checking that both LLDB and simple backtraces are printed, followed by disassembly and unwind sections. A focused regression should cover the `simple_backtrace` argument bug.
