# Research: sources/linux/drivers/gpu/drm/i915/display/intel_display_wa.h

## Purpose
`intel_display_wa.h` declares the display workaround interface and enumerates known display workarounds. It gives callers a stable way to query hardware-specific workaround applicability by symbolic workaround name.

## Important APIs/data structures
The header declares `intel_display_wa_apply()` and `__intel_display_wa()`. It defines `enum intel_display_wa`, listing workaround IDs such as `INTEL_DISPLAY_WA_1409120013`, `INTEL_DISPLAY_WA_16025573575`, and `INTEL_DISPLAY_WA_22021048059`. The convenience macro `intel_display_wa(display, wa)` passes both the enum value and its stringified name to `__intel_display_wa()`.

The header also handles `intel_display_needs_wa_16023588340()`: for `I915` builds it is an inline false helper, while non-I915 builds expect an external implementation.

## Control flow
The header has no standalone runtime flow. The macro call path stringifies the workaround enum and delegates selection to `__intel_display_wa()`. The enum comment documents the maintenance rule: every enum entry must have a corresponding switch case and the list should remain sorted by lineage number.

## Dependencies
The header depends on `linux/types.h` and an opaque `struct intel_display`. It is intentionally small so many display modules can query workarounds without pulling in register definitions.

## Integration points
Feature code includes this header to gate workaround-specific behavior. The apply function is used by display initialization. The enum is the shared contract between workaround definitions and all call sites.

## Risks
Adding an enum without updating `__intel_display_wa()` produces a runtime warning and false result. Removing or renaming an enum can break many call sites. The I915/non-I915 split for WA 16023588340 means behavior differs by build target and needs deliberate coordination.

## Test/build signals
Compile-time signals include unresolved enum or helper names. Runtime signals include missing-workaround warnings from the default switch case and expected workaround activation on platform/stepping-specific tests.
