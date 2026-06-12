# Research: sources/linux/include/uapi/sound/hdsp.h

## Purpose
This header defines the ALSA hwdep UAPI for RME Hammerfall DSP-family cards. It exposes IO type identification, peak/RMS metering, configuration state, firmware upload, version reporting, matrix mixer dump, and H9632 analog extension board detection.

## Important APIs and Data Structures
The `enum HDSP_IO_Type` identifies Digiface, Multiface, H9652, H9632, RPM, or undefined hardware. Metering uses `struct hdsp_peak_rms` with input/playback/output peak and RMS arrays. Configuration uses `struct hdsp_config_info`, firmware upload uses `struct hdsp_firmware`, version info uses `struct hdsp_version`, mixer state uses `struct hdsp_mixer` with `HDSP_MATRIX_MIXER_SIZE`, and H9632 extension state uses `struct hdsp_9632_aeb`.

IOCTLs include `SNDRV_HDSP_IOCTL_GET_PEAK_RMS`, `GET_CONFIG_INFO`, `UPLOAD_FIRMWARE`, `GET_VERSION`, `GET_MIXER`, and `GET_9632_AEB`.

## Control Flow
A control application opens the HDSP hwdep node, queries version/configuration, optionally uploads firmware, reads peak/RMS meters and mixer matrix values, and checks model-specific extension-board state. Firmware upload passes a pointer to firmware words through the hwdep ioctl.

## Dependencies
It conditionally includes `linux/types.h` on Linux. It relies on ALSA hwdep infrastructure and ioctl command encoding from the surrounding userspace/kernel include environment.

## Integration Points
This header is used by HDSP-specific mixer/control tools and the ALSA HDSP driver. It complements generic ALSA mixer/PCM APIs by exposing hardware-specific clock, sync, routing, and metering state.

## Risks
The firmware pointer is an ABI pointer and must be handled through safe copy/compat paths. Fixed array sizes encode hardware channel counts; userspace must not assume they match every model equally. Matrix mixer size is fixed at 2048 entries and should be treated as an ABI constant.

## Test and Build Signals
Tests should compile userspace includes, query version and config on supported hardware, read peak/RMS and mixer matrices, and verify firmware upload rejects bad pointers or wrong-sized images. Model-specific tests should confirm H9632 AEB flags only on relevant hardware.
