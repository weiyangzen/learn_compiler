# Research: sources/llvm-project/libcxxabi/src/cxa_handlers.cpp

## Purpose
Implements standard get/execute functions for terminate, unexpected, and new handlers.

## Important APIs/Data Structures
Defines `std::get_unexpected`, `std::__unexpected`, `std::unexpected`, `std::get_terminate`, `std::__terminate`, `std::terminate`, and `std::get_new_handler`. It reads handler globals declared in `cxa_handlers.h`.

## Control Flow
Getters atomically load current handler pointers. `__unexpected` calls the handler and aborts if it returns. `__terminate` calls the handler, aborting if it returns or throws. `terminate` first checks current caught native exception state and uses that exception's stored terminate handler when present; otherwise it uses the global terminate handler.

## Dependencies
Uses standard exception/new headers, `abort_message`, exception globals/layout helpers, private typeinfo include, and libc++ atomic support.

## Integration Points
Called by exception runtime failure paths, standard library APIs, and default handler setup.

## Risks
Terminate must avoid throwing; the code catches handler exceptions only when exceptions are enabled. Access to exception globals uses the fast nullable path to avoid allocation during termination.

## Test/Build Signals
Handler getter/setter tests, terminate behavior tests, and no-exceptions builds validate this file.
