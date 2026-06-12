# Research: sources/linux/drivers/fsi/fsi-sbefifo.c

## Purpose
This FSI client driver exposes the POWER Self Boot Engine FIFO as a kernel command API and userspace character device. It sends SBEFIFO commands, reads responses, handles reset/cleanup, parses SBE status blocks, and creates platform children such as OCC.

## Important APIs/Data Structures
`struct sbefifo` stores the FSI device, cdev device, lock, health flags, async FFDC state, and timeouts. `struct sbefifo_user` tracks per-open pending command buffer and custom timeouts. Exported APIs are `sbefifo_submit()` and `sbefifo_parse_status()`. Register constants define UP/DOWN FIFO banks, status bits, reset/EOT controls, SBE mailbox state, and FIFO depths.

## Control Flow
Probe allocates `sbefifo`, takes a parent reference, allocates an FSI minor, registers a char device, creates OF platform children, and exposes a timeout attribute. Kernel submissions lock the device, clean/reset hardware if needed, collect async FFDC, send command words to UP FIFO with EOT, read DOWN FIFO until EOT, and return response length. Userspace writes stage a command or magic reset request; read executes the staged command and copies response. Failures trigger reset attempts and can mark the FIFO broken for next use.

## Dependencies
The driver depends on FSI device/slave accessors, FSI char-device minor helpers, uaccess/iov_iter, vmalloc, OF platform child creation, UAPI ioctls, and SBEFIFO command/status definitions from public headers.

## Integration Points
It binds to FSI engine type `0x22`. OCC devices are usually created as children below it. Other kernel code calls `sbefifo_submit()` and `sbefifo_parse_status()` for SBE chip-ops.

## Risks
Timeouts, FIFO EOT handling, reset requests, parity errors, and async FFDC require careful state transitions. User commands must be word-aligned and bounded. Overflow returns may still leave useful truncated data, while non-overflow errors trigger hardware reset.

## Test/Build Signals
Runtime signals include char device creation (`sbefifoN`), timeout sysfs attribute, clean SBE state, successful FIFO cleanup, command send/read without timeout, valid SBE status signature, and child platform device creation.
