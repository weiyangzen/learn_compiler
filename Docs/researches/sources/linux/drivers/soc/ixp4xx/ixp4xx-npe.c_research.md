# Research: sources/linux/drivers/soc/ixp4xx/ixp4xx-npe.c

## Purpose
This file implements support for the Intel IXP4xx Network Processor Engines. It resets and registers available NPE coprocessors, loads NPE firmware into instruction/data memory, starts engines, and exports message send/receive APIs for client drivers.

## Important APIs and Data Structures
Exports include `npe_names`, `npe_running`, `npe_request`, `npe_release`, `npe_load_firmware`, `npe_send_message`, `npe_recv_message`, and `npe_send_recv_message`. The file maintains a static `npe_tab` for three NPEs and uses firmware image structures with magic, id, block table, and code blocks. Numerous helpers operate on execution context store registers, mailbox/FIFO status, and reset state.

## Control Flow
Probe gets the IXP4xx syscon regmap, iterates three memory resources, checks feature bits for each NPE, maps registers, resets the engine, marks valid engines, and populates child devices when OF is present. Firmware loading validates file size, magic, endianness, NPE id, target CPU family, block table boundaries, and instruction/data memory limits before writing blocks and starting the NPE. Message helpers write or read two-word FIFO messages with timeout polling.

## Dependencies
The driver depends on firmware loading, DMA/memory-mapped I/O primitives, syscon/regmap, IXP4xx CPU feature helpers, platform/OF APIs, and public NPE consumer headers.

## Integration Points
Client drivers request an NPE by id, load firmware names `NPE-A`, `NPE-B`, or `NPE-C`, and exchange two-word mailbox messages. The driver also populates OF child devices such as crypto subdevices.

## Risks
Firmware parsing is low-level and rejects mismatched or malformed images; swapped firmware is modified in memory after detection. Reset and debug-instruction flows rely on polling with short microsecond timeouts and raw register ordering. Engines already running reject firmware loads with `-EBUSY`. Global static NPE state means probe/remove lifetime must match exported handle use.

## Test and Build Signals
Build with `CONFIG_IXP4XX_NPE` and firmware loader support. Runtime signals include one or more NPEs registering, reset success, firmware load log with functionality/revision, `npe_running` true after load, and message round-trip success. Negative tests should cover bad firmware magic, wrong NPE id, unavailable NPE feature bits, and timeout paths.
