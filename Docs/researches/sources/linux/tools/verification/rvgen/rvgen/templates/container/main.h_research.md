# Research: sources/linux/tools/verification/rvgen/rvgen/templates/container/main.h

## Purpose
Minimal header template for a generated runtime-verification container monitor.

## Important APIs/data structures
Contains only SPDX/comment structure and serves as the generated `<model>.h` body for container monitors.

Observed top-level signals: no additional top-level symbols beyond the file role.

## Control flow
Copied by the generator without runtime control flow.

## Dependencies
No direct includes or declarations.

## Integration points
Included by the generated container `main.c` template.

## Risks
Any future container metadata must be added explicitly; this header provides no compile-time interface.

## Test/build signals
Successful generation means the file exists and compiles when included by the generated container C file.
