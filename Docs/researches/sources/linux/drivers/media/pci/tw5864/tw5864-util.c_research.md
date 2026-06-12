# Research: sources/linux/drivers/media/pci/tw5864/tw5864-util.c

## Purpose
`tw5864-util.c` implements byte access to the TW5864 indirect register space. Many decoder, audio, motion-detection, and board-control registers are reached through this indirect control/data pair rather than direct MMIO offsets.

## Important APIs/data structures
The two exported driver helpers are `tw5864_indir_writeb(struct tw5864_dev *dev, u16 addr, u8 data)` and `tw5864_indir_readb(struct tw5864_dev *dev, u16 addr)`. They use the `tw_readl()` and `tw_writel()` macros from `tw5864.h` with `TW5864_IND_CTL`, `TW5864_IND_DATA`, `TW5864_RW`, and `TW5864_ENABLE`.

## Control flow
Writes poll the busy bit in `TW5864_IND_CTL`, log if the retry count expires, write data to `TW5864_IND_DATA`, and then issue an indirect write command. Reads poll before issuing an indirect read command, poll again for completion, log timeouts, and return `TW5864_IND_DATA`.

## Dependencies
The file depends on `tw5864.h` for device state, MMIO helper macros, and register constants. It depends on the PCI device only for error logging.

## Integration points
`tw5864.h` wraps these functions as `tw_indir_readb(addr)` and `tw_indir_writeb(addr, data)` for call sites with a local `dev`. The video layer uses them heavily during input setup, format/status reads, default decoder programming, and motion-detection configuration.

## Risks
Timeouts are logged but the functions still continue or return whatever data register value is present, so hardware stalls can propagate bad state. The busy-wait loop has no sleep, making it appropriate only for short hardware transactions. Concurrent indirect access relies on higher-level serialization; the helper itself does not lock.

## Test/build signals
Build validation is linkage with `tw5864-video.o`. Runtime signals include no retry-exhausted errors during probe or streaming, correct video standard/status reads, and stable writes to indirect input and DDR timing registers.
