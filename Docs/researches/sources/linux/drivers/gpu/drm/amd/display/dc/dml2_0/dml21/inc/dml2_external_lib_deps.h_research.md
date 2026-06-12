# Research: sources/linux/drivers/gpu/drm/amd/display/dc/dml2_0/dml21/inc/dml2_external_lib_deps.h

## Purpose

`dml2_external_lib_deps.h` is a minimal dependency shim for the DML2.1 external library interface. It centralizes inclusion of OS-level types needed by DML2 top-level headers.

## Important APIs/Data Structures

The file declares no functions or structs. Its only active content is the include guard and `#include "os_types.h"`.

## Control Flow

There is no runtime control flow. Preprocessing enters the include guard and includes `os_types.h`.

## Dependencies

The file depends directly on `os_types.h`. Any DML2 top-level headers that include this shim inherit the OS type definitions and bool/integer support provided there.

## Integration Points

This header is part of the DML2 external-library include surface. It lets common DML2 headers depend on a single local shim rather than including platform type headers directly at every interface boundary.

## Risks

Because the file is intentionally thin, any missing platform type must be added to `os_types.h` or to a broader dependency shim. Adding many dependencies here would widen the external interface and could introduce include-order issues.

## Test/Build Signals

The main build signal is successful compilation of DML2 public headers that include this file. Include-order tests are useful: `dml_top.h` and related top-level DML2 headers should compile when included from a clean translation unit with only this dependency chain.
