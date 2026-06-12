# Research: sources/linux/include/soc/qcom/cmd-db.h

## Purpose
This header exposes Qualcomm Command DB lookup APIs. Command DB maps resource identifiers to hardware addresses, auxiliary data, and hardware slave/type information used by RPMh and related power/resource drivers.

## Important APIs/Data Structures
`enum cmd_db_hw_type` defines hardware classes: invalid, ARC, VRM, BCM, and all. Public functions under `CONFIG_QCOM_COMMAND_DB` are `cmd_db_read_addr()`, `cmd_db_read_aux_data()`, `cmd_db_match_resource_addr()`, `cmd_db_read_slave_id()`, and `cmd_db_ready()`. Disabled-config inline stubs return zero, `ERR_PTR(-ENODEV)`, `false`, or `-ENODEV`.

## Control Flow
Consumers typically call `cmd_db_ready()`, then resolve a resource string to an address or aux-data pointer. The match helper compares resource addresses with Command DB semantics. When the feature is disabled, calls fail fast through inline stubs.

## Dependencies
The header includes `<linux/err.h>` for `ERR_PTR()` and error values. It depends on kernel integer and bool types being available through normal include chains.

## Integration Points
It is used by Qualcomm RPMh, interconnect, regulator, clock, and power-domain style drivers that need firmware-described resource addresses. It complements `tcs.h` and `rpmh.h`, where resolved resource addresses are sent as TCS commands.

## Risks
Resource IDs are strings, so misspellings or missing database entries surface as zero/error returns. Callers must handle disabled-config stubs and not dereference aux-data error pointers. Slave ID return type is an enum but the disabled stub returns `-ENODEV`.

## Test/Build Signals
Build signals include both `CONFIG_QCOM_COMMAND_DB=y/m` and disabled configurations compiling. Runtime signals include Command DB readiness, nonzero expected addresses, valid aux-data lengths, and successful downstream RPMh resource programming.
