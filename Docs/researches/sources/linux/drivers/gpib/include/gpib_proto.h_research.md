# Research: sources/linux/drivers/gpib/include/gpib_proto.h

## Purpose
This header declares gpib_common core entry points, ioctl/file operations, timer helpers, and high-level IEEE-488 operations used by board drivers and common code.

## Important APIs/data structures
Declarations include file operations `ibopen()`, `ibclose()`, `ibioctl()`, board lifecycle helpers, timer helpers, serial polling, and user-visible operations such as `ibcac()`, `ibcmd()`, `ibrd()`, `ibwrt()`, `iblines()`, `ibrpp()`, `ibsic()`, `ibsre()`, `ibpad()`, `ibsad()`, `ibeos()`, `ibwait()`, and `ibstatus()`. The inline `usec_to_jiffies()` converts microsecond timeouts into jiffies with rounding.

## Control flow
This header does not implement the operations, but it defines the call graph surface: user file/ioctl handling enters gpib_common functions, which dispatch to `struct gpib_interface` methods provided by board drivers.

## Dependencies
It includes `<linux/fs.h>` and references `struct gpib_board`, `struct gpib_descriptor`, and status queue types defined elsewhere in the gpib_common headers.

## Integration points
Listed drivers implement the lower `struct gpib_interface` callbacks that these high-level functions call. The timeout conversion helper supports common timer setup.

## Risks
The prototypes are broad and central; signature changes would affect most board and common code. `usec_to_jiffies()` uses integer division based on `HZ`, so extreme timeout values should be checked by callers for overflow or policy limits.

## Test/build signals
Successful link of gpib_common with all board drivers validates these declarations. Runtime signals include ioctl-driven reads, writes, waits, serial polls, and timeout handling reaching the correct board callbacks.
