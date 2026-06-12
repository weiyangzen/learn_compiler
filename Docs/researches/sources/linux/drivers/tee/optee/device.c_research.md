# Research: sources/linux/drivers/tee/optee/device.c

## Purpose
`device.c` enumerates Trusted Applications exposed by OP-TEE's device-enumeration pseudo TA and registers them as Linux TEE bus client devices.

## Important APIs/Data Structures
The public functions are `optee_enumerate_devices()` and `optee_unregister_devices()`. Internally it uses a fixed pseudo TA UUID, `tee_client_open_context()`, `tee_client_open_session()`, `tee_client_invoke_func()`, `struct tee_client_device`, and optional sysfs attribute `need_supplicant`.

## Control Flow
Enumeration opens an OP-TEE client context, opens a public session to the enumeration PTA, queries the required output buffer size, allocates a kernel shared-memory buffer, invokes again to retrieve a UUID array, then registers one `optee-ta-<uuid>` device per UUID. Device registration attaches the TEE bus type and a release callback; supplicant-dependent enumeration adds the `need_supplicant` attribute. Unregister scans the TEE bus and unregisters devices whose names start with `optee-ta`.

## Dependencies
It depends on the TEE client API, UUID helpers, the TEE bus, OP-TEE error codes from `optee_private.h`, and the pseudo TA command IDs `PTA_CMD_GET_DEVICES*`.

## Integration Points
`core.c`, `smc_abi.c`, and `ffa_abi.c` call enumeration during probe, supplicant connection, and RPMB scanning. Registered devices are consumed by OP-TEE TA client drivers on `tee_bus_type`.

## Risks
The first query accepts `TEEC_ERROR_SHORT_BUFFER` as a sizing signal; changing that contract breaks enumeration. Device names are used for unregister filtering, so naming drift can leak devices. A failure registering one UUID aborts later registrations. The `need_supplicant` show method returns zero bytes by design, so consumers must treat file presence as the signal.

## Test/Build Signals
Runtime signals include successful pseudo TA session open, two-pass UUID retrieval, `optee-ta-*` devices appearing on the TEE bus, `need_supplicant` file presence for supplicant devices, graceful `-ENODEV` when RPMB storage is unavailable, and clean bus cleanup on OP-TEE removal.
