# Research: sources/linux/drivers/iio/pressure/rohm-bm1390.c

## Purpose
This is an I2C regmap-based IIO driver for the ROHM BM1390 pressure sensor. It supports raw pressure/temperature reads, data-ready triggered buffering, hardware FIFO buffering with watermark interrupts, and regulator-backed chip initialization.

## Important APIs/Data Structures
`bm1390_regmap` defines volatile, precious, read-only, and no-increment register behavior. `struct bm1390_data` stores regmap, IRQ, trigger state, timestamps, watermark, FIFO/sample state, and a mutex. `struct bm1390_data_buf` defines buffered pressure/temp/timestamp layout. IIO scan masks require pressure whenever temperature is buffered.

## Control Flow
Probe creates a regmap, enables regulators through managed helpers, initializes the chip, verifies ids, allocates IIO device state, and sets up buffer/trigger support based on IRQ presence. Direct reads start continuous measurement, sleep for worst-case conversion time, read pressure or temp, then stop measurement. FIFO mode configures watermark, enables WMI and FIFO, starts continuous measurement, flushes FIFO entries with reconstructed timestamps, and disables FIFO on buffer shutdown. IRQ handling distinguishes data-ready and watermark paths and either polls a trigger or flushes FIFO.

## Dependencies
The driver depends on I2C, regmap, regulators, IIO triggers and buffers, bitfield helpers, cleanup guards, and mutexes.

## Integration Points
It binds to OF compatible `rohm,bm1390glv-z` and I2C id `bm1390glv-z`. User space can use direct raw reads, triggered buffers, or hardware FIFO watermarks depending on IRQ wiring. Regmap tables encode the sensor's special FIFO/status semantics.

## Risks
FIFO reads require a strict sequence; comments note that accessing other registers mid-FIFO can drop samples, so mutex coverage is critical. Direct reads use continuous mode because one-shot is incompatible with IIR. Timestamp reconstruction depends on IRQ timing and FIFO level sanity.

## Test/Build Signals
Build with I2C, regmap, regulators, and IIO buffer/trigger support. Runtime tests should cover no-IRQ direct mode, IRQ data-ready mode, FIFO watermark bounds, FIFO flush timestamps, regulator failures, and chip id/reset behavior.

