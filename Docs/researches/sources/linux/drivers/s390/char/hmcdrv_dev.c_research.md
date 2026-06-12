# Research: sources/linux/drivers/s390/char/hmcdrv_dev.c

## Purpose
`hmcdrv_dev.c` exposes HMC drive FTP services as a misc character device named `hmcdrv`. Userspace writes an ASCII FTP-like command, seeks/reads or writes file content, and the driver forwards the request through the generic HMC FTP layer.

## Important APIs/Data Structures
The file defines `struct hmcdrv_dev_node` wrapping a `struct miscdevice`, `hmcdrv_dev_fops`, and public lifecycle functions `hmcdrv_dev_init()` and `hmcdrv_dev_exit()`. File operations include `hmcdrv_dev_open()`, `hmcdrv_dev_release()`, `hmcdrv_dev_seek()`, `hmcdrv_dev_read()`, and `hmcdrv_dev_write()`.

The active command string is stored in `file->private_data`; `hmcdrv_dev_transfer()` performs retry-wrapped calls to `hmcdrv_ftp_cmd()`.

## Control Flow
Open rejects nonblocking and read-only access, probes/starts HMC FTP service, and initializes per-open command storage. Userspace writes a command such as `dir /` or `get file`, then reads data at the current file offset; write data is used for put/append style commands. `llseek(SEEK_END)` resets command state so the next write is parsed as a new command. Transfers retry `-EBUSY` a small fixed number of times with sleeps before returning failure.

Release shuts down the HMC FTP service for that open instance and frees command storage. Module/device init registers the misc device; exit deregisters it.

## Dependencies
The file depends on miscdevice registration, Linux file operations, user-copy helpers, capabilities/open flags, sleep delays, allocation, and the generic HMC FTP API in `hmcdrv_ftp.h`.

## Integration Points
The HMC drive module calls `hmcdrv_dev_init()` and `hmcdrv_dev_exit()`. `hmcdrv_ftp.c` parses and executes the command strings submitted through this character device, while cache and backend files perform the actual transfer.

## Risks
The command is per-open mutable state and must be reset deliberately between operations. Nonblocking I/O is rejected because backend operations can wait. Retrying `-EBUSY` with fixed sleeps affects user-visible latency. The open path starts backend services, so release must always balance startup to avoid stale refcounts.

## Test/Build Signals
Build signals include miscdevice and HMC FTP symbols. Runtime validation should cover open flag rejection, command write/read sequencing, `SEEK_END` command reset, busy retry behavior, user-copy faults, service startup/shutdown reference balance, and misc device deregistration.
