# Research: sources/linux/drivers/hid/intel-ish-hid/Makefile

## Purpose
This Makefile assembles the Intel ISH HID stack into kernel objects. It separates the ISHTP bus core, PCI IPC provider, HID client glue, and optional firmware loader into distinct modules controlled by Kconfig.

## Important APIs/Data Structures
- `intel-ishtp.o` contains ISHTP protocol, client, bus, DMA, buffer, and loader helper objects.
- `intel-ish-ipc.o` contains the PCI/IPC hardware provider objects.
- `intel-ishtp-hid.o` contains HID LL glue and the HID ISHTP client.
- `intel-ishtp-loader.o` contains the optional firmware loader client.
- `ccflags-y += -I $(src)/ishtp` adds the local ISHTP headers to include search paths.

## Control Flow
When `CONFIG_INTEL_ISH_HID` is enabled, the build links the base ISHTP core, IPC provider, and HID client modules. When `CONFIG_INTEL_ISH_FIRMWARE_DOWNLOADER` is enabled, it additionally links the firmware loader module. Object lists define the internal link composition of each module.

## Dependencies
- Kconfig symbols from `Kconfig`.
- Source files under `ishtp/`, `ipc/`, and the top-level Intel ISH HID directory.
- Local include path for headers such as `client.h`, `ishtp-dev.h`, and `bus.h`.

## Integration Points
- Maps configuration choices to actual compilation units.
- Ensures the HID client and firmware loader can include ISHTP internal headers.
- Defines module boundaries that affect init ordering and symbol exports.

## Risks
- Module split means the ISHTP bus must be available before late-init client drivers register.
- Missing an object from `intel-ishtp-objs` can break exported helper availability for IPC/HID clients.
- Include path broadens access to internal headers, increasing coupling between top-level clients and ISHTP internals.

## Test/Build Signals
- Successful builds under `CONFIG_INTEL_ISH_HID=m/y` validate the base object graph.
- Successful builds under `CONFIG_INTEL_ISH_FIRMWARE_DOWNLOADER=m/y` validate optional loader linkage.
- The Makefile is the primary build signal tying the researched implementation files into modules.
