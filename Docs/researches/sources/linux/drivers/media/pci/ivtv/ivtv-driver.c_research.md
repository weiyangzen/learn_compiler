# Research: sources/linux/drivers/media/pci/ivtv/ivtv-driver.c

## Purpose
`ivtv-driver.c` is the main PCI driver lifecycle file for Conexant CX23415/CX23416 based ivtv boards. It defines module parameters, PCI matching, card autodetection, device allocation, PCI resource setup, memory mapping, GPIO/I2C/subdevice initialization, stream registration, first-open firmware initialization, removal cleanup, module registration, and exported symbols used by companion modules.

## Important APIs/Data Structures
- `ivtv_pci_tbl[]` matches Conexant iTVC15/iTVC16 PCI device IDs.
- Module parameters configure card type, tuner/radio overrides, video standard, buffer sizes, I2C mode/clock, debug masks, YUV mode, PCI latency, and first minor.
- `ivtv_probe()` is the main PCI probe entry point.
- `ivtv_remove()` reverses probe, stops active streams/firmware, frees IRQs and controls, exits I2C, and unregisters V4L2 state.
- `ivtv_init_on_first_open()` loads firmware, initializes decoder output, sets initial frequency/input/standard, enables interrupts, and sets up controls on first file open.
- Utility exports include `ivtv_set_irq_mask()`, `ivtv_clear_irq_mask()`, `ivtv_set_output_mode()`, `ivtv_get_output_stream()`, `ivtv_msleep_timeout()`, `ivtv_waitq()`, and `ivtv_read_eeprom()`.
- `ivtv_ext_init` is an exported extension callback used for modules such as `ivtv-alsa`.

## Control Flow
Module load validates basic parameters and registers a PCI driver. Probe allocates `struct ivtv`, registers the V4L2 device, processes user options and card autodetection, initializes core locks/workers/state, initializes the cx2341x control handler, sets up PCI/DMA/resources, maps encoder/decoder/register memory, initializes GPIO and I2C, optionally reads Hauppauge EEPROM, chooses tuner/radio defaults, counts inputs, registers subdevices, configures VBI/YUV/stream buffer sizes, initializes output controls when needed, disables interrupts, requests the IRQ, then sets up and registers stream devices. Firmware is intentionally deferred until `ivtv_init_on_first_open()`, which retries firmware load, reads revisions, loads CX25840 firmware if needed, selects initial input/frequency/standard, initializes MPEG decoder for output cards, enables DMA/interrupts, and applies default controls. Remove stops capture/decode, halts firmware, disables interrupts, stops workers, cleans streams/DMA/I2C/controls/IRQ, frees VBI buffers, unregisters V4L2, and frees the instance.

## Dependencies
This file depends on most ivtv internal modules: fileops, I2C, firmware, queue, UDMA, IRQ, mailbox, streams, ioctl, cards, VBI, routing, controls, and GPIO. It also depends on Linux PCI, DMA mapping, V4L2 device/control/subdevice APIs, tuner EEPROM parsing, CX25840/SAA7115 chip APIs, XC2028 tuner firmware configuration, kernel worker/thread APIs, and module infrastructure.

## Integration Points
- `ivtv-cards.c/h` provide board metadata and capabilities.
- `ivtv-i2c.c` registers card-defined subdevices and is reopened for certain IR blaster cases.
- `ivtv-gpio.c` installs a GPIO subdevice before I2C probing.
- `ivtv-firmware.c` is invoked on first open and during removal.
- `ivtv-streams`, `ivtv-fileops`, `ivtv-ioctl`, `ivtv-routing`, `ivtv-vbi`, `ivtv-yuv`, `ivtv-irq`, and `ivtv-udma` consume initialized `struct ivtv` state.
- Exported symbols are used by ivtv framebuffer, ALSA, UDMA, firmware, and IR-related companion paths.

## Risks
Probe has many staged resources with several error paths; cleanup ordering must match initialization ordering. Deferred firmware load means open-time failures can occur after device nodes were registered. EEPROM/card autodetection can change card descriptors after initial option processing. Reinitializing I2C for IR blaster support must not leave stale clients. IRQ masks and worker startup are timing sensitive. Buffer-size module parameters directly influence memory allocation and stream behavior. Output-mode arbitration is protected by a spinlock but depends on callers releasing streams correctly.

## Test/Build Signals
Build signals include successful module compilation, valid exports, and correct references to all internal modules. Runtime signals include module load logs, PCI probe success, V4L2 device node registration, I2C/GPIO subdevice discovery, first-open firmware revision logs, successful stream registration, and clean module removal without active DMA/IRQ leaks. Hardware tests should cover encoder-only and decoder-capable cards, Hauppauge EEPROM cards, unknown-card fallback, radio presence, and first-open retry behavior.
