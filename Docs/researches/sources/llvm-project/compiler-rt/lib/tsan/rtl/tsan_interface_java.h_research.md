# Research: sources/llvm-project/compiler-rt/lib/tsan/rtl/tsan_interface_java.h

## Purpose
This header declares the JVM-facing TSan interface for Java or mixed Java/C++ verification. It documents how a JVM should notify TSan about heap lifecycle, GC compaction, Java monitors, finalization, and raw synchronization.

## Important APIs/Data Structures
It defines `typedef unsigned long jptr` for Java-side pointer-sized addresses. Declared APIs cover initialization/finalization, allocation/free/move, allocation search, finalizer synchronization, mutex lock/unlock/read-lock operations, recursive mutex unlock/restore for `Object.wait`, and raw acquire/release/release_store primitives.

## Control Flow
The header has no executable control flow. Its comments define callback ordering: `__tsan_java_init` must precede other callbacks, `__tsan_java_fini` is called on application exit, allocation callbacks may be omitted for race-irrelevant objects, and recursive unlock return values must be passed back to recursive lock restore.

## Dependencies
The header is intentionally self-contained except for defining `INTERFACE_ATTRIBUTE` if the including context has not already done so. It uses C linkage for ABI stability.

## Integration Points
Implementations live in `tsan_interface_java.cpp`. JVMs combine these callbacks with the normal C++ TSan access APIs for plain accesses and with `__tsan_atomic*` for volatile or atomic Java behavior. The header references `lit_tests/java_*.cpp` as usage examples.

## Risks
The interface is low-level and trusts the JVM to provide unique monitor addresses, aligned heap ranges, and correctly aggregated memory events. ABI changes to `jptr` or exported names would break external JVM integrations.

## Test/Build Signals
Build signals include C and C++ include compatibility and exported symbol linkage from JVM-like test harnesses. Runtime tests should validate callback sequencing, recursive monitor counts, heap compaction semantics, and finalizer synchronization.
