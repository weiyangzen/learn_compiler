# Research: sources/linux/drivers/media/pci/ivtv/ivtv-firmware.c

## Purpose
`ivtv-firmware.c` manages CX23415/CX23416 firmware lifecycle. It loads encoder and optional decoder firmware images, halts and resets firmware/hardware blocks, finds firmware mailboxes, pings firmware, reports versions, initializes the MPEG decoder with a small boot MPEG stream, checks for firmware death, and restarts firmware when idle.

## Important APIs/Data Structures
- `ivtv_firmware_init()` halts hardware, copies firmware, starts SPU/VPU execution, locates encoder/decoder mailboxes, and pings firmware.
- `ivtv_halt_firmware()` sends halt commands when possible, clears mailbox pointers, stops hardware blocks, initializes SDRAM refresh/precharge, and waits for SDRAM.
- `ivtv_firmware_versions()` queries and logs encoder/decoder firmware revisions.
- `ivtv_init_mpeg_decoder()` configures decoder source, starts playback, loads `v4l-cx2341x-init.mpg` into decoder memory, schedules DMA, and stops playback.
- `ivtv_firmware_check()` pings encoder/decoder/audio paths and may call `ivtv_firmware_restart()` if the card is idle.
- `load_fw_direct()` requests a firmware file, validates exact size, and writes it as 32-bit words to MMIO memory.
- `ivtv_search_mailbox()` scans mapped firmware memory for a magic cookie and returns the mailbox address.

## Control Flow
First open calls `ivtv_firmware_init()` through `ivtv_init_on_first_open()`. The init path halts any previous firmware, loads encoder firmware and decoder firmware on CX23415, enables processor blocks, scans for mailboxes, pings firmware, and checks YUV filter tables for decoder-capable chips. Decoder-capable cards then run `ivtv_init_mpeg_decoder()`. During open or other checks, `ivtv_firmware_check()` verifies firmware health; if no capture or decode is active, failures trigger a full restart and restoration of standards, decoder setup, framebuffer, OSD alpha, and output routing.

## Dependencies
The file depends on `ivtv-driver.h`, mailbox APIs, YUV filter checking, ioctl/routing helpers, card descriptors, Linux firmware loading, and SAA7127 routing constants. It uses cx2341x firmware filenames and firmware command constants. It assumes mapped encoder/decoder/register memory is already valid.

## Integration Points
- `ivtv-driver.c` invokes firmware initialization on first open and halt on remove.
- `ivtv-fileops.c` checks firmware health during open.
- Mailbox code uses mailbox pointers initialized here.
- Routing/ioctl code restores standards and OSD state during firmware restart.
- YUV and framebuffer integrations depend on restart restoration hooks.

## Risks
Firmware file sizes are strict; wrong firmware versions or packaging cause init failure. MMIO writes use raw 32-bit copies and assume firmware alignment and size. Mailbox scanning depends on firmware memory cookies. Restart is only attempted when idle; active stream failures return I/O errors. Hardware reset sequencing and sleeps are timing sensitive. Decoder initialization depends on an external init MPEG firmware asset.

## Test/Build Signals
Build signals include valid firmware constants and command definitions. Runtime signals include firmware load logs, encoder revision `0x02060039` warning behavior, decoder revision logs on CX23415, successful mailbox pings, first-open success, restart messages after idle firmware failure, and clean halt on remove. Firmware assets should be present with exact sizes declared by this file.
