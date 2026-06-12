# Research: sources/gcc/libstdc++-v3/testsuite/libstdc++-xmethods/array.cc

## Purpose
- This debugger-facing test creates standard library objects and relies on `dg-final` GDB probes to validate libstdc++ xmethods such as `size()`, `empty()`, `front()`, `back()`, `get()`, or element access.

## Important APIs/Data Structures
- `dg-final` xmethod probes expressed as debugger-evaluated method calls

## Control Flow
- The file is compile- or link-oriented and relies on declarations/instantiations in namespace scope rather than a runtime driver.
- The executable only needs to reach the debugger stop point; xmethod results are validated by evaluating methods through GDB rather than by C++ assertions in the process itself.

## Dependencies
- Direct headers: `<array>`
- Harness directives: `// { dg-do run { target c++11 } }`; `// { dg-options "-g -O0" }`; `// { dg-final { note-test a.size() 10 } }`; `// { dg-final { note-test a.empty() false } }`; `// { dg-final { note-test a1.empty() true } }`; `// { dg-final { note-test a1.size() 0 } }`; `// { dg-final { note-test a.front() 100 } }`; `// { dg-final { note-test a.back() 109 } }`
- Requires libstdc++ xmethods to be registered in the debugger for the method calls in `dg-final` probes to succeed.

## Integration Points
- Acts as a contract test between libstdc++ container semantics and debugger-side xmethod implementations.
- Uses DejaGnu `dg-final` commands as the final integration point where non-C++ tooling decides pass/fail.

## Risks
- Xmethod tests can fail because of debugger integration issues even when the underlying C++ containers are correct, so failures need debugger/runtime triage.

## Test/Build Signals
- Primary mode: `// { dg-do run { target c++11 } }`
- Contains 17 `dg-final` debugger expectations.
- Requires C++11 support for compilation or execution.
