# Research: sources/linux/drivers/net/dsa/mxl862xx/mxl862xx-host.h

## Purpose

This header declares the MxL862xx host transport lifecycle, command wrapper, and reset APIs.

## Important APIs and Data Structures

- `mxl862xx_host_init()` initializes host-side work items.
- `mxl862xx_host_shutdown()` cancels host-side work items.
- `mxl862xx_api_wrap()` sends a firmware command with payload buffer, size, read/write direction, and quiet error mode.
- `mxl862xx_reset()` issues a switch software reset.
- The APIs operate on `struct mxl862xx_priv` from `mxl862xx.h`.

## Control Flow

The header has no runtime flow. It exposes functions implemented in `mxl862xx-host.c`.

## Dependencies

It includes `mxl862xx.h` for the private driver structure. It relies on standard kernel types such as `u16` and `bool`.

## Integration Points

The MxL862xx core driver includes this header to initialize host transport, call firmware APIs, reset the switch, and shut down pending work during remove or error paths.

## Risks

Callers must pass correctly sized packed payloads and choose the `read` flag correctly. `quiet` only suppresses command error logging; it does not change transport behavior. Host shutdown must be called before freeing `struct mxl862xx_priv` because CRC error work stores that pointer.

## Test and Build Signals

Compilation validates prototypes against `mxl862xx-host.c` and driver users. Runtime validation is successful command execution through `mxl862xx_api_wrap()` and clean module unload without pending work.
