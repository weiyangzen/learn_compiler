# Research: sources/linux/include/sound/soc-usb.h

## Purpose
This header defines ASoC USB offload integration, allowing SoC audio components to track USB sound devices, supported formats, route controls, connection status, and offload jack setup.

## Important APIs and Data Structures
`enum snd_soc_usb_kctl` selects card-route or PCM-route control data. `struct snd_soc_usb_device` represents a USB sound device with card/chip indices, capture/playback PCM index arrays, stream counts, and list linkage. `struct snd_soc_usb` represents a SoC USB backend port with list linkage, ASoC component, connection-status callback, route-info callback, and private data. Enabled APIs find supported formats, connect/disconnect USB devices, look up private data, set up offload jacks, update offload routes, allocate/free/add/remove backend ports. Disabled builds provide stubs returning errors or no-ops.

## Control Flow
A SoC component allocates and registers a USB backend port. USB sound device discovery calls connect with a `snd_soc_usb_device`; removal calls disconnect. Offload route controls query or update mapped card/PCM route data, and format checks determine whether a USB stream can be offloaded for a direction.

## Dependencies
The header depends on ASoC core types, PCM hardware parameters, devices, jacks, list management, and `CONFIG_SND_SOC_USB`. It bridges USB sound state into ASoC but does not include USB-specific structures directly.

## Integration Points
It connects USB audio devices with SoC DSP/offload components and ASoC route controls. The callback model lets component drivers maintain private mapping policy while common code handles connection and control plumbing.

## Risks
Disabled stubs return a mixture of `-EINVAL`, `-ENODEV`, `NULL`, no-op, and `ERR_PTR(-ENOMEM)`, so callers need configuration-aware error handling. Capture path fields are marked untested in comments, indicating higher risk for capture offload. Route arrays and PCM index arrays must have lifetimes matching the USB device record.

## Test and Build Signals
Build signals include configurations with and without `CONFIG_SND_SOC_USB`. Runtime signals include USB connect/disconnect callbacks, supported-format acceptance/rejection, correct card/PCM offload route values, jack setup for offload, and clean port list removal.
