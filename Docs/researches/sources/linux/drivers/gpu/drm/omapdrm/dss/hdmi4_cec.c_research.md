# Research: sources/linux/drivers/gpu/drm/omapdrm/dss/hdmi4_cec.c

## Purpose

`hdmi4_cec.c` implements Linux CEC framework support for the OMAP4 HDMI core. It maps HDMI CEC registers to CEC adapter operations, powers and clocks the HDMI core for CEC use, handles RX/TX interrupts, manages logical and physical addresses, and registers/unregisters the adapter.

## Important APIs/Data Structures

- HDMI CEC register macros define the CEC device, setup, TX, RX, interrupt, FIFO, and logical-address registers.
- `hdmi_cec_adap_ops` implements `adap_enable`, `adap_log_addr`, and `adap_transmit`.
- `hdmi4_cec_irq()` translates CEC interrupt status to `cec_transmit_done()` and `cec_received_msg()` notifications.
- `hdmi4_cec_init()` allocates and registers a `cec_adapter` with transmit, logical address, passthrough, and remote-control capabilities.
- `hdmi4_cec_set_phys_addr()` forwards the physical address to the CEC core.

## Control Flow

- `hdmi4_cec_init()` allocates the adapter with `cec_allocate_adapter()`, stores the wrapper pointer in `core->wp`, disables the CEC clock initially, and registers the adapter on the HDMI platform device.
- Enabling the adapter powers the HDMI core through `hdmi4_core_enable()`, programs the wrapper CEC clock divider for 2 MHz, clears TX/RX FIFOs, clears interrupt status, enables wrapper core IRQ and core CEC interrupt masks, calibrates CEC, and clears possible startup bus irregularity status.
- Disabling the adapter masks CEC and wrapper core interrupts, clears wrapper core status, disables the CEC clock divider, and powers the HDMI core down through `hdmi4_core_disable()`.
- Transmit clears the TX FIFO and status, sets retry count, writes initiator/destination, handles polling messages, writes opcode/operands, and triggers transmit with operand count.
- RX interrupt handling drains all valid FIFO frames, builds `struct cec_msg`, reports messages to the CEC framework, and clears each frame from hardware.

## Dependencies

- Linux kernel, IO, platform, and allocation APIs.
- Linux CEC framework through `media/cec.h` included by `hdmi.h`.
- Local HDMI/DSS helpers from `dss.h`, `hdmi.h`, `hdmi4_core.h`, and `hdmi4_cec.h`.
- Core power functions `hdmi4_core_enable()`/`hdmi4_core_disable()` implemented in `hdmi4.c`.

## Integration Points

- `hdmi4.c` calls `hdmi4_cec_init()` during component bind, `hdmi4_cec_uninit()` during unbind, `hdmi4_cec_irq()` from the HDMI IRQ handler, and `hdmi4_cec_set_phys_addr()` from EDID/HPD paths.
- The CEC adapter stores `struct hdmi_core_data` as driver data and uses `core->base`/`core->wp` for register access.
- Wrapper IRQ enable/status functions are used to route HDMI core CEC interrupts through the wrapper interrupt path.

## Risks

- FIFO clear loops use fixed retry counts without delays in some cases; hardware latency changes could produce false `-EIO`.
- RX message length is clamped to `CEC_MAX_MSG_SIZE - 2`, discarding excess bytes while still reporting a shortened message.
- Adapter enable powers the HDMI core even when display output is off, so reference counting with video and EDID paths must stay correct.
- Register writes assume the HDMI core is runtime-powered and CEC clocked; callers must not bypass `adap_enable`.
- Logical-address handling accumulates bits for addresses but only clears all on invalid address, matching framework expectations but worth preserving carefully.

## Test/Build Signals

- Build coverage requires `CONFIG_OMAP4_DSS_HDMI_CEC`; otherwise stubs in the header are used.
- Runtime signals include CEC adapter registration, successful adapter enable/disable, logical address programming, RX message delivery, TX completion, and retry/NACK reporting.
- Hardware tests should cover display off CEC operation, EDID physical address updates, hot-unplug invalidation, transmit-only ping messages, messages with operands, and RX FIFO drain with multiple queued frames.
