# Research: sources/linux/include/linux/mfd/qcom_rpm.h

## Purpose
`qcom_rpm.h` is a minimal public interface for Qualcomm RPM MFD clients. It forward-declares the RPM controller object, names the active and sleep RPM state IDs, and exposes the write API used by consumers that need to send resource requests to the RPM firmware.

## Important APIs/Data Structures
The only data structure is the opaque `struct qcom_rpm`, which prevents consumers from depending on the controller internals. `QCOM_RPM_ACTIVE_STATE` and `QCOM_RPM_SLEEP_STATE` define the two request contexts accepted by the write API. `qcom_rpm_write(struct qcom_rpm *rpm, int state, int resource, u32 *buf, size_t count)` sends a resource payload to RPM for a selected state.

## Control Flow
Consumers obtain a `struct qcom_rpm *` from the RPM MFD/core driver, prepare a `u32` payload, choose active or sleep state, and call `qcom_rpm_write()`. The implementation is outside this header; this file only fixes the call signature and state constants so child drivers and the core agree on how requests are submitted.

## Dependencies
The header includes `<linux/types.h>` for `u32` and `size_t`. It otherwise keeps dependencies intentionally small and does not expose regmap, mailbox, firmware, or transport-specific details.

## Integration Points
The integration point is the RPM resource write boundary. Regulator, clock, power-domain, or other RPM-backed drivers can use the same opaque RPM object and state IDs without learning the MFD internals. The `resource` integer is an ABI-like selector interpreted by the RPM implementation/firmware.

## Risks
The API accepts plain `int` state and resource values, so invalid state IDs or resource numbers are possible at compile time. Payload size is expressed as a `count` of `u32` entries, not bytes; callers must not confuse the units. Because the buffer is mutable in the prototype, callers should assume the implementation may inspect it synchronously and should avoid passing transient or incorrectly aligned storage.

## Test/Build Signals
Build signals are straightforward: RPM consumers should compile with only the opaque declaration and `qcom_rpm_write()` prototype. Runtime signals require integration tests or platform boot logs showing successful active/sleep resource writes, expected RPM acknowledgements, and no firmware errors for resource IDs or payload lengths.
