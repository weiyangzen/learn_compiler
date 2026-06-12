# Research: sources/linux/drivers/acpi/nfit/intel.h

## Purpose
`intel.h` is the ABI contract for Intel-specific NFIT DSM payloads and status bits. It does not implement behavior itself; instead it defines the packed structures, constants, and exported operation-table declarations that `intel.c` and `core.c` depend on.

## Important APIs/Data Structures
The file defines the SMART payload format in `struct nd_intel_smart`, security payloads such as `struct nd_intel_get_security_state`, `struct nd_intel_set_passphrase`, `struct nd_intel_unlock_unit`, and erase/overwrite request shapes, plus firmware-activation payloads for both DIMM and bus scope.

Important constant groups include:
- Intel SMART validity bits like `ND_INTEL_SMART_SHUTDOWN_COUNT_VALID`
- Generic status values such as `ND_INTEL_STATUS_INVALID_PASS`
- Security state bits such as `ND_INTEL_SEC_STATE_LOCKED`
- Firmware activation states/results like `ND_INTEL_FWA_ARMED` and `ND_INTEL_DIMM_FWA_SUCCESS`
- Bus activation capability/status codes such as `ND_INTEL_BUS_FWA_CAP_OSQUIESCE`

The public integration points are the extern declarations for `intel_security_ops`, `intel_fw_ops`, and `intel_bus_fw_ops`.

## Control Flow
There is no executable control flow in this header. Its effective control flow is contractual: callers populate or read these packed structures, pass them through `ND_CMD_CALL`, and then branch based on the status bits and state enums defined here.

In practice, `intel.c` uses these definitions in three phases:
1. Build DSM payloads from userspace/libnvdimm requests.
2. Send them through the NFIT core command path.
3. Decode returned status/state fields using the macros in this header.

## Dependencies
The header depends on the generic libnvdimm and NFIT type system for the operation-table declarations and on the kernel’s packed-structure layout rules for ABI fidelity.

It is tightly coupled to Intel platform firmware behavior; the payload definitions are effectively part of the firmware/kernel boundary.

## Integration Points
`core.c` indirectly uses these definitions when exposing Intel family commands and when populating shutdown/SMART status. `intel.c` uses nearly every structure and status macro directly.

Because the structures are `__packed`, they also serve as the precise wire format expected by ACPI DSM invocations and by the generic `nd_cmd_pkg` wrappers.

## Risks
ABI drift is the central risk. If firmware changes field meanings or sizes, this header becomes wrong in a way that may still compile cleanly.

Some status values are overloaded or aliased, especially around overwrite/query-overwrite behavior, so higher-level code must interpret them in the correct command context.

The header also assumes little-endian, fixed-layout behavior as expressed by the packed structures; incorrect padding would break command transport.

## Test/Build Signals
The strongest build signal is successful compilation of `intel.c` and correct structure-size assumptions throughout the NFIT command path.

There are no explicit static assertions in this header, so runtime command success is the practical signal that the payload definitions still match firmware expectations.
