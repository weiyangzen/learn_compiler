# Research: sources/linux/include/linux/soc/qcom/mdt_loader.h

## Purpose
Declares Qualcomm MDT firmware loader helpers used by remoteproc and PAS clients to load segmented firmware images and metadata.

## Important APIs/Data Structures
Macros identify MDT segment type bits and relocatable images. APIs include `qcom_mdt_load()`, `qcom_mdt_pas_load()`, `qcom_mdt_load_no_init()`, `qcom_mdt_read_metadata()`, and `qcom_mdt_get_size()`. Disabled builds return `-ENODEV` or `ERR_PTR(-ENODEV)`.

## Control Flow
A remoteproc or secure-loader client obtains firmware, optionally reads metadata, determines total image size, and loads segments into memory or a PAS context.

## Dependencies
Depends on firmware objects, devices, physical addresses, memory regions, optional firmware names, and Qualcomm SCM PAS context support.

## Integration Points
Qualcomm modem, ADSP, CDSP, WCNSS, and other remote processors use MDT loading during boot/authentication.

## Risks
Segment layout, relocation, and metadata parsing are security-sensitive. Wrong physical address or PAS context can fail authentication or corrupt memory.

## Test/Build Signals
Build signals are remoteproc/SCM users compiling. Runtime signals include correct size calculation, metadata parse success, PAS load success, and remote processor boot.
