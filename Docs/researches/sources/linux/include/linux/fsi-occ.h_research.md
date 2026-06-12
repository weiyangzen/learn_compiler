# Research: sources/linux/include/linux/fsi-occ.h

## Purpose
`fsi-occ.h` declares the FSI OCC client interface and response status constants for communicating with IBM On-Chip Controller firmware.

## Important APIs/Data Structures
The header defines OCC response codes such as `OCC_RESP_CMD_IN_PRG`, `OCC_RESP_SUCCESS`, invalid command/length/data, checksum/internal/bad-state errors, and critical exception/init/watchdog/OCB/hardware failures. `OCC_MAX_RESP_WORDS` caps response size. The primary API is `fsi_occ_submit(struct device *dev, const void *request, size_t req_len, void *response, size_t *resp_len)`.

## Control Flow
Client code builds an OCC request, submits it against a device, and receives response bytes and final length. The returned response code indicates command progress or firmware result.

## Dependencies
It forward-declares `struct device` and relies on standard size types supplied by includers.

## Integration Points
OCC hardware-monitoring or platform management drivers use this interface over FSI transport to issue firmware commands and parse responses.

## Risks
Response buffers must be sized for `OCC_MAX_RESP_WORDS`; callers must handle in-progress and critical status codes. Incorrect length handling can truncate firmware responses.

## Test/Build Signals
Build coverage comes from OCC FSI clients. Runtime signals include successful OCC command submission, invalid-command error paths, and maximum response size handling.
