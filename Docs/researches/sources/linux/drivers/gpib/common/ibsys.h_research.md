# Research: sources/linux/drivers/gpib/common/ibsys.h

## Purpose
This header provides internal declarations shared by the common GPIB OS layer and library helper layer. It also centralizes common Linux includes and address limits used by the shared implementation.

## Important APIs/Data Structures
The header declares board allocation helpers, status queue helpers, serial-poll helpers, and autopoll entry points: `gpib_allocate_board`, `gpib_deallocate_board`, `num_status_bytes`, `push_status_byte`, `pop_status_byte`, `get_gpib_status_queue`, `get_serial_poll_byte`, and `autopoll_all_devices`. It defines `MAX_GPIB_PRIMARY_ADDRESS` as 30 and `MAX_GPIB_SECONDARY_ADDRESS` as 31.

## Control Flow
There is no executable control flow in the header. It enables `gpib_os.c` and `iblib.c` to call across their compilation-unit boundary while both are linked into `gpib_common.o`.

## Dependencies
The header depends on `gpibP.h`, kernel scheduling, error, module, allocation, memory-management, timer, I/O, user-copy, IRQ, and DMA headers. Those includes make it a relatively broad internal common header rather than a narrow public API.

## Integration Points
`gpib_os.c` includes this header to reach library and queue declarations. `iblib.c` includes it to reach common board/status infrastructure and exported prototypes implemented in the OS layer. The Makefile links both consumers into one composite object.

## Risks
The broad include set can hide missing includes in implementation files and increase rebuild coupling. The address limit constants must remain consistent with command/address validation and GPIB address encoding macros used elsewhere in the common layer.

## Test/Build Signals
The header's main signal is successful compilation of `gpib_os.o` and `iblib.o` without implicit declarations. Any signature drift between this header and the implementations should fail at compile time.
