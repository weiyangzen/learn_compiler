# Research: sources/linux/tools/testing/selftests/drivers/net/mlxsw/spectrum/devlink_resources.sh

## Purpose
This Spectrum-1 selftest validates devlink KVD resource profiles and minimum/maximum resource sizing behavior.

## Important APIs/Data Structures
It uses `KVD_PROFILES`, `KVD_CHILDREN`, and `KVDL_CHILDREN` from `devlink_lib_spectrum.sh`. Public tests are `profiles_test`, `resources_min_test`, and `resources_max_test`.

## Control Flow
Setup reads KVD defaults. Profile tests apply `default`, `scale`, and `ipv4_max`. Minimum tests set each child to `size_min`, with linear subresources minimized as needed. Maximum tests minimize all resources, compute available capacity for one child, test near-max, overflow rejection, and exact max when not skipped.

## Dependencies
It sources forwarding `lib.sh` and `devlink_lib_spectrum.sh`, requiring devlink resource set/get, reload, jq, and Spectrum-1 hardware.

## Integration Points
The file exercises the driver-facing devlink resource API and relies on the helper library to restore defaults.

## Risks
Exact maximum is skipped for `hash_single` and `hash_double` due to an observed issue, so coverage is intentionally partial there. Resource changes require reloads and can affect later tests if cleanup fails.

## Test/Build Signals
Signals are successful profile application, minimum sizing reloads, near-max success, overflow rejection, exact-max success where enabled, and final cleanup restoring defaults.
