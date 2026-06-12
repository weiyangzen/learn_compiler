# Research: sources/linux/drivers/peci/request.c

## Purpose
This file builds, executes, retries, interprets, and frees PECI requests. It is the command encoding layer between high-level PECI users and controller-specific byte transfers.

## Important APIs/Data Structures
- `peci_request_alloc()` and `peci_request_free()` manage fixed-buffer `struct peci_request` objects.
- `peci_request_status()` maps PECI completion codes to Linux errno values.
- `peci_request_xfer()` serializes controller transfers with `controller->bus_lock`.
- `peci_request_xfer_retry()` retries commands that return retry/resource completion codes with exponential backoff and sets the PECI retry bit.
- Typed readers extract response data: `peci_request_data_readb/w/l/q()`, `peci_request_dib_read()`, and `peci_request_temp_read()`.
- Transfer constructors implement GetDIB, GetTemp, RdPkgConfig, RdPCIConfigLocal, RdEndpointConfig PCI, and RdEndpointConfig MMIO.

## Control Flow
Callers allocate a request with command-specific TX/RX lengths, fill command bytes using little-endian unaligned helpers, and execute through either direct transfer or retry transfer. Retry-capable commands loop until transfer error, success/non-retry completion, interruptible sleep, or timeout. Successful requests are returned to callers for status/data extraction and must then be freed.

## Dependencies
The file depends on public PECI request/device definitions, PCI address encoding helpers, unaligned little-endian accessors, jiffies/scheduler timing, and controller transfer callbacks registered by hardware drivers.

## Integration Points
`device.c` uses GetDIB and package config reads for discovery. `cpu.c` exports higher-level CPU helper APIs on top of these request constructors. Hardware controller drivers only see the final `struct peci_request` byte buffers and lengths.

## Risks
Only commands with completion codes can use `peci_request_status()`; Ping, GetDIB, and GetTemp are explicitly excluded. Retry logic assumes `tx.buf[1]` is a retry/control byte, so it must not be used with commands that do not follow that layout. Request buffers are fixed size, guarded by `WARN_ON_ONCE`, so new commands with larger payloads need request structure changes. Interruptible retry sleeps can surface `-ERESTARTSYS`.

## Test/Build Signals
Build signals include successful export of `PECI` namespace symbols and no unaligned helper type issues. Runtime tests should cover successful reads of each command family, completion-code mapping for retry/invalid/error cases, timeout behavior, and concurrent users serializing on `bus_lock`.
