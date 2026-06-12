# Research: sources/linux/samples/mei/mei-amt-version.c

## Purpose

Userspace Intel MEI sample client that connects to the AMT host interface and queries/prints AMT code version information.

## Important APIs and Data Structures

Defines `struct mei` connection state, MEI connect ioctl `IOCTL_MEI_CONNECT_CLIENT`, send/receive helpers using `write`, `select`, and `read`, AMT host-interface message headers, version structures, status codes, and formatting helpers.

## Control Flow

The program opens `/dev/mei0`, connects to the AMT client GUID, validates protocol version, sends an AMT version request, waits with timeout for a response, validates status/length, prints BIOS and component version strings, and closes the MEI fd on exit or error.

## Dependencies

Depends on the MEI kernel driver, `/dev/mei0`, `linux/mei.h`, AMT firmware exposing the expected client/protocol, libc ioctl/select/read/write APIs, and packed AMT message layouts.

## Integration Points

Built as `mei-amt-version`; demonstrates userspace use of the MEI character device for Intel AMT host-interface commands.

## Risks

Protocol version or GUID mismatch prevents connection; timeout math sets `tv_usec` from milliseconds times 1,000,000 and should be treated carefully; packed structure sizes must match firmware ABI; device permissions may block access.

## Test and Build Signals

Build with exported MEI headers. Runtime signals are successful connect logs when verbose, valid AMT response status, printed version table, and clean deinit on error.
