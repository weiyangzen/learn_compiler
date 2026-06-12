# Research: sources/linux/drivers/accel/habanalabs/goya/Makefile

## Purpose

This Makefile fragment defines the set of Goya-specific object files that must be linked into the HabanaLabs driver build when Goya support is enabled. It is a build-graph declaration rather than executable logic.

## Important APIs and Data Structures

The file exposes one make variable:

- `HL_GOYA_FILES`

Its value is a whitespace-separated object list:

- `goya/goya.o`
- `goya/goya_security.o`
- `goya/goya_hwmgr.o`
- `goya/goya_coresight.o`

In kernel make terms, this variable is effectively a small data structure representing the Goya per-ASIC compilation unit set. There are no functions, macros beyond standard make syntax, or control structures in this file.

## Control Flow

There is no runtime control flow. The only meaningful flow is build-time expansion:

1. A parent Makefile includes or references this fragment.
2. `HL_GOYA_FILES` is expanded into the larger HabanaLabs object list.
3. Kbuild compiles each listed `.c` file into the corresponding `.o`.
4. The objects are linked into the final driver module or built-in kernel object.

The ordering in the variable can matter for readability and, in some build systems, link ordering, though this file alone does not show the consuming rule.

## Dependencies

- Linux kernel Kbuild / GNU make syntax
- Parent HabanaLabs Makefile logic that consumes `HL_GOYA_FILES`
- Source files implied by the object list:
  - `sources/linux/drivers/accel/habanalabs/goya/goya.c`
  - `sources/linux/drivers/accel/habanalabs/goya/goya_security.c`
  - `sources/linux/drivers/accel/habanalabs/goya/goya_hwmgr.c`
  - `sources/linux/drivers/accel/habanalabs/goya/goya_coresight.c`

## Integration Points

- This file integrates the Goya ASIC implementation into the shared HabanaLabs driver build.
- `goya_security.o` indicates that Goya security policy is a distinct compilation unit, parallel to the larger Gaudi2 security implementation elsewhere in the driver tree.
- `goya_hwmgr.o` and `goya_coresight.o` show that hardware-management and tracing/debug subsystems are modularized and linked alongside the core Goya device logic.

## Risks

- The fragment is extremely small, so its main risks are omission or drift:
  - forgetting to add a new required Goya object here causes link failures or missing functionality
  - leaving a stale object here after refactors causes build breaks
- Because the file uses a simple variable assignment, correctness depends entirely on the parent build logic consuming `HL_GOYA_FILES` consistently.
- If object ordering is significant in the parent link rule, unreviewed reordering here could have subtle consequences, though that cannot be proven from this file alone.

## Test/Build Signals

- Primary signal is successful Kbuild compilation and linkage of the HabanaLabs driver with Goya enabled.
- Missing source files, renamed objects, or syntax errors would fail at make time immediately.
- Secondary signal is runtime feature presence on Goya systems: core device bring-up, security initialization, hardware management, and coresight/debug support all depend on the corresponding object files being compiled in.
