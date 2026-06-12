# Research: sources/llvm-project/lldb/unittests/TestingSupport/Host/NativeProcessTestUtils.h

## Purpose
This header supplies mocks and fake memory for unit tests around `NativeProcessProtocol` implementations.

## Important APIs/Data Structures
`MockDelegate` mocks native-process delegate callbacks. `MockProcess<T>` derives from a concrete native process type and mocks resume, halt, detach, signal, kill, auxv, module, and memory operations. `FakeMemory` backs simple address-based reads and writes with a byte vector.

## Control Flow
`MockProcess` adapts LLDB's buffer-based `ReadMemory` and `WriteMemory` overrides into GoogleMock-friendly methods returning `llvm::Expected`. `SetBreakpoint` routes to hardware or software breakpoint methods. `FakeMemory` bounds-checks an address, clips size to available data, and returns either bytes written/read or a string error.

## Dependencies
The file depends on `NativeProcessProtocol`, LLVM testing error support, GoogleMock, and LLDB core types brought into scope.

## Integration Points
Native process and breakpoint tests can instantiate `MockProcess` over platform-specific process classes while controlling memory and delegate behavior.

## Risks
The file uses global `using namespace` directives in a header, which can leak names into consumers. Mock method signatures intentionally avoid some override warnings and require care when base interfaces change.

## Test/Build Signals
Compilation failures often mean `NativeProcessProtocol` changed. Runtime test failures can indicate memory adapter, breakpoint dispatch, or delegate callback regressions.
