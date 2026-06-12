# Research: sources/gcc/libsanitizer/sanitizer_common/sanitizer_deadlock_detector_interface.h

## Purpose
This header is the abstract public interface for sanitizer deadlock detection. It defines the version-sensitive mutex layout, report format, callback surface, and backend factory used by the runtime.

## Important APIs/Data Structures
`DDMutex` changes shape depending on `SANITIZER_DEADLOCK_DETECTOR_VERSION`: version 1 stores an id and creation stack, while version 2 stores an id, recursion count, and atomic owner pointer. `DDFlags` currently exposes `second_deadlock_stack`, `DDReport` stores up to 20 cycle edges, `DDCallback` supplies unwind and tid hooks, and `DDetector` defines the virtual lifecycle and mutex event API.

## Control Flow
The header itself contains no algorithm. It codifies the expected call sequence: create physical and logical thread records, call mutex-init/before-lock/after-lock/before-unlock/destroy hooks as the program runs, and query `GetReport` after potential deadlock events.

## Dependencies
It depends on sanitizer internal definitions and atomics. The backend implementations provide the actual factory and virtual method bodies.

## Integration Points
Sanitizer runtimes, mutex interceptors, and backend-specific implementations all meet at this interface. It is the ABI contract that lets the runtime select version 1 or version 2 without rewriting the surrounding instrumentation logic.

## Risks
The interface explicitly documents that the feature is still a work in progress. The version macro changes `DDMutex` layout, so mixed compilation units must agree on the selected version. A mismatch would be an ABI bug, not just a logic bug.

## Test/Build Signals
The `#error` on an unsupported detector version is the strongest build-time signal. Successful subclassing of `DDetector` and consistent `DDMutex` layout across the build are the critical integration signals.
