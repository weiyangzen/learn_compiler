# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/mlxsw_lib.sh

## Purpose
Shared mlxsw helper library for Spectrum revision gating and descriptor-capacity lookup.

## Important APIs and Data Structures
Initializes `MLXSW_CHIP` from `devlink -j dev info $DEVLINK_DEV`, derives `MLXSW_SPECTRUM_REV`, and exports `mlxsw_on_spectrum`, `mlxsw_only_on_spectrum`, and `mlxsw_max_descriptors_get`.

## Control Flow
On source, it determines the current driver/revision or skips if devlink info is unavailable. Callers can test exact or minimum revisions such as `2+`; unsupported revisions log xfail via `log_test_xfail`. Descriptor lookup returns hard-coded maxima per Spectrum revision.

## Dependencies
Depends on `devlink`, `jq`, `$DEVLINK_DEV`, and logging helpers from the broader selftest environment.

## Integration Points
Used by mlxsw QoS and scale tests to avoid running hardware-inapplicable cases and to parameterize descriptor expectations.

## Risks
Hard-coded revision and descriptor tables must be updated for new hardware. If `MLXSW_CHIP` is preset incorrectly, all gates and size calculations are wrong. Non-Spectrum drivers produce stderr but no normal fallback.

## Test/Build Signals
Build signal is source-time success. Runtime signals include xfail logs for unsupported revisions and descriptor values consumed by callers.
