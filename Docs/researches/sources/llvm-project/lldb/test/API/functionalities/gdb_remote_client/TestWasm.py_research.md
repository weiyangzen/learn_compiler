# Research: sources/llvm-project/lldb/test/API/functionalities/gdb_remote_client/TestWasm.py

## Purpose
Exercises WebAssembly debugging over GDB-remote, including module loading, split DWARF-like external debug sections, call stacks, and locals.

## Important APIs and Data Structures
`format_register_value`, `WasmStackFrame`, `WasmCallStack`, and `FakeMemory` model wasm register, stack, and linear-memory data. `MyResponder` implements wasm process info, `qRegisterInfo`, libraries XML, memory reads, breakpoints, `qWasmCallStack`, and `qWasmLocal`.

## Control Flow
The tests convert YAML fixtures with `yaml2obj`, expose them as remote wasm modules, verify section load addresses for embedded and external debug sections, then run a simple debugging session that sets a breakpoint, maps a fake call stack, and reads local variables `a` and `b` from fake memory.

## Dependencies
Depends on LLDB's Python API, `lldbsuite.test.lldbtest`, decorators, `gdbclientutils`, `lldbgdbclient.GDBRemoteTestBase`, and the in-file mock GDB-remote responder behavior. Some tests also consume YAML object fixtures from this same listed subset through `createTarget` or `yaml2obj`. It uses the listed `simple.yaml`, `test_wasm_embedded_debug_sections.yaml`, `test_wasm_external_debug_sections.yaml`, and `test_sym.yaml` fixtures.

## Integration Points
Covers the wasm process plugin, remote library-list module loading, wasm-specific packets, debug-file search paths, DWARF section discovery, and LLDB frame/variable APIs.

## Risks
Wasm addresses combine module id and section offsets; mistakes in address composition, external debug lookup, or local-variable memory reads can break source-level wasm debugging.

## Test and Build Signals
The signal is an LLDB API test pass: a mock remote connection reaches the expected stopped/running state, command output matches `self.expect`, and assertions on process, target, thread, breakpoint, register, memory, or module state hold. Decorators such as `skipIfRemote`, `skipIfXmlSupportMissing`, and target-specific skips gate unsupported hosts.
