# Research: sources/linux/drivers/media/pci/saa7134/saa7134-reg.h

## Purpose

`saa7134-reg.h` defines PCI IDs, MMIO register offsets, task-relative register macros, DMA channel register macros, and bit masks for the saa7130/7133/7134/7135 family. It is the shared register vocabulary used by the core, capture paths, I2C, audio, TS, VBI, input, Empress, DVB, and GO7007 support.

## Important APIs/Data Structures

- PCI ID fallback definitions cover SAA7130, SAA7133, SAA7134, and SAA7135.
- DMA register macros `SAA7134_RS_BA1(n)`, `SAA7134_RS_BA2(n)`, `SAA7134_RS_PITCH(n)`, and `SAA7134_RS_CONTROL(n)` address channels 0 through 6, with control bits for burst size, byte/word swap, and memory enable.
- Core control/status macros define FIFO sizing, main control clock/task-enable bits, DMA status, AV status, IRQ enable/report/status registers, and GPIO IRQ masks.
- Video decoder/scaler macros define source timing, task A/B offsets, VBI/video geometry, scale/filter/phase, clipping/output format, and data paths.
- Bus and audio definitions cover I2C, NICAM/FM audio, I2S, audio PLL/clock, analog IO, DSP state for SAA7133/7135, transport-stream registers, GPIO mode/status registers, and special/test modes.

## Control Flow

This header has no runtime control flow. Its macro design affects control flow elsewhere by allowing call sites to select task-relative scaler/VBI registers with `TASK_A` or `TASK_B`, select DMA channel registers by index, and set individual task/IRQ/GPIO/audio bits atomically through shared register access helpers.

## Dependencies

The header is included by all listed saa7134 implementation files and assumes the including code provides register read/write helpers such as `saa_readb`, `saa_writeb`, `saa_writel`, and bitwise update helpers. It also depends on kernel PCI ID definitions but supplies local fallbacks when those IDs are absent.

## Integration Points

- Core uses main-control, IRQ, FIFO, GPIO, and DMA status definitions.
- TS, DVB, Empress, and GO7007 use TS interface and RS channel 5 definitions.
- VBI uses task-relative VBI geometry, data-path, output-format, and DMA channel 2/3 definitions.
- I2C uses the attribute/status, data, clock, and timer offsets.
- TV audio uses audio, DSP, I2S, and analog IO offsets.
- Input and GPIO helpers use GPIO mode/status and GPRESCAN definitions.

## Risks

- Register offsets mix byte offsets and dword offsets; callers must use the matching `saa_readb`/`saa_writeb` or shifted dword register form.
- Typos or duplicated defines can silently hide register naming mistakes because macros do not type-check hardware semantics.
- Task-relative macros rely on correct `TASK_A`/`TASK_B` offsets; wrong task selection can program the wrong scaler/VBI path.
- Shared bit masks make unrelated modules sensitive to accidental register-wide writes.
- The source snapshot contains a duplicate `SAA7134_CHROMA_CTRL1_FCTC` define.

## Test/Build Signals

- Build coverage across every saa7134 module is the primary validation for macro names and offset use.
- Runtime validation comes from successful video/VBI/TS/audio/I2C/GPIO operation because this header touches all those paths.
- Register tracing or debug logs can confirm that byte versus dword offset usage matches expected hardware addresses.
- Static analysis should flag duplicate definitions and direct numeric register uses that could be replaced by these macros.
