# Research: sources/linux/drivers/media/usb/gspca/jl2005bcd.c

## Purpose
This file implements a gspca subdriver for Jeilin JL2005B/C/D cameras using vendor-specific bulk commands and a workqueue-driven bulk data loop. It supports either CIF-family or VGA-family mode tables based on firmware ID probing.

## Important APIs/Data Structures
`struct sd` embeds `gspca_dev`, stores the six-byte firmware ID, workqueue, block size, and current mode metadata. `cif_mode` and `vga_mode` describe the two possible resolution sets using `V4L2_PIX_FMT_JL2005BCD`. Command helpers include `jl2005c_write2()`, `jl2005c_read1()`, `jl2005c_read_reg()`, and `jl2005c_write_reg()`.

## Control Flow
Probe calls `sd_config()`, which enables bulk mode, reads firmware ID registers, classifies cameras with firmware byte high nibble `0x4` as CIF, sets block size, and initializes the work item. `sd_start()` chooses a stream-start command sequence by requested width and schedules `jl2005c_dostream()`. The workqueue requests a new frame, reads a header block from endpoint `0x82`, validates the `JL` signature, computes remaining bytes from header byte `0x07` and block size, then reads and adds data until the frame completes. `sd_stop0()` flushes the work item while temporarily releasing `usb_lock`.

## Dependencies
The driver depends on gspca bulk setup, kernel workqueues, synchronous USB bulk messages, V4L2 pixel format definitions for JL2005BCD, and private firmware conventions. It uses endpoints 3 for commands, 0x84 for command replies, and 0x82 for data.

## Integration Points
The USB table matches `0979:0227`. The gspca core supplies video registration and one small bulk URB, but actual frame reads use a separately allocated workqueue buffer. Frame delivery still goes through `gspca_frame_add()`.

## Risks
Firmware detection is heuristic and based on limited known IDs. The workqueue exits on short reads or invalid signatures, which may stop streaming rather than resynchronize. `bytes_left` is derived from camera data and block size. Lock handling around `flush_work()` is deliberate and should not be simplified without checking deadlock behavior.

## Test/Build Signals
Build signal is successful subdriver compilation with workqueue and gspca APIs. Runtime checks should include firmware ID logging, correct CIF/VGA mode selection, all four stream-start paths, streamoff/disconnect without workqueue hang, and valid JL2005BCD frame payload sizes reaching userspace.
