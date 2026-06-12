# Research: sources/linux/drivers/gpu/drm/xe/compat-i915-headers/vlv_iosf_sb_reg.h

## Purpose
This compatibility header forwards Valleyview IOSF sideband register definitions from i915 to Xe display code.

## Important APIs/data structures
- It includes `../../i915/vlv_iosf_sb_reg.h`.
- No local definitions are added.

## Control flow
There is no executable logic.

## Dependencies
It depends on the i915 sideband register header being available and source-compatible.

## Integration points
The stubbed `vlv_iosf_sb.h` API and any shared display code using sideband register constants resolve those constants through this shim.

## Risks
Forwarded constants may be irrelevant to Xe runtime paths. If a sideband path accidentally executes with the stub API, register constants will look valid while the accesses do nothing.

## Test/build signals
Successful Xe display compilation is the primary signal. Runtime validation requires confirming no real Xe path depends on Valleyview IOSF accesses.
