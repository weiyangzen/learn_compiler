# Research: sources/linux/drivers/staging/media/ipu3/ipu3-css-fw.c

## Purpose

`ipu3-css-fw.c` implements firmware discovery, validation, DMA mapping, cleanup, diagnostic logging, optical-black grid sizing, and parameter-pointer lookup for the IPU3 CSS driver. It is the executable counterpart to the firmware file structures declared in `ipu3-css-fw.h` and the ABI structures declared in `ipu3-abi.h`.

The core responsibility is to load an IPU3 firmware file from the Linux firmware search path, reject malformed or incompatible firmware headers before use, identify required bootloader and SP binaries, map every firmware binary into IMGU-accessible DMA memory, and provide helper accessors used later by CSS pipeline configuration.

## Important APIs/Data Structures

The file exports four functions through `ipu3-css-fw.h`: `imgu_css_fw_init`, `imgu_css_fw_cleanup`, `imgu_css_fw_obgrid_size`, and `imgu_css_fw_pipeline_params`.

`imgu_css_fw_init(struct imgu_css *css)` loads firmware into `css->fw`, interprets `css->fw->data` as `struct imgu_fw_header`, stores it in `css->fwp`, validates the file and binary headers, records indices for bootloader and SP firmware in `css->fw_bl` and `css->fw_sp[]`, allocates `css->binary`, and copies each firmware blob into a DMA mapping.

`imgu_css_fw_cleanup(struct imgu_css *css)` releases all DMA mappings in `css->binary`, frees the binary mapping array, releases `css->fw`, and clears pointers. It is used both for normal teardown and error unwinding from initialization.

`imgu_css_fw_obgrid_size(const struct imgu_fw_info *bi)` derives the optical black grid buffer size from an ISP binary's internal maximum dimensions, `IMGU_OBGRID_TILE_SIZE`, `IPU3_UAPI_ISP_VEC_ELEMS`, page alignment, `struct ipu3_uapi_obgrid_param`, and firmware-reported stripe count.

`imgu_css_fw_pipeline_params(...)` validates a firmware parameter descriptor against the selected pipeline binary's memory initializer size and returns a pointer into the passed `binary_params` block at `par->offset`. It warns when the firmware-reported parameter size differs from the expected C struct size and fails if the firmware region is smaller than expected.

## Control Flow

Firmware initialization first tries three firmware names in compatibility order: `IMGU_FW_NAME_IPU_20161208`, `IMGU_FW_NAME_20161208`, and `IMGU_FW_NAME`. Any non-ENOENT failure or final failure is returned to the caller.

After a file is loaded, the code validates the top-level header size and binary count using `struct_size`. It then logs the firmware version, binary count, and file size. For every binary header, it validates the program-name offset and bounded string length, verifies blob section sizes add up to the total blob size, and ensures the blob range is inside the firmware file.

Type-specific validation follows. Bootloader binaries populate `css->fw_bl` and must expose MMIO/DMEM offsets within `css->iomem_length`. SP and SP1 binaries populate `css->fw_sp[0]` and `css->fw_sp[1]` and must have all relevant firmware communication offsets inside `css->iomem_length`. ISP binaries are checked for valid pipeline mode, stripe count not exceeding `IPU3_UAPI_MAX_STRIPES`, output and viewfinder format counts/ranges below `IMGU_ABI_FRAME_FORMAT_NUM`, positive bounded block dimensions, and in-file memory-offset tables for parameter/config/state classes. Valid ISP binaries are logged by `imgu_css_fw_show_binary`.

After all binary headers are checked, initialization requires one bootloader, one SP, and one SP1 binary. It allocates the DMA mapping array and then maps/copies every blob. Any validation or allocation failure reaches a shared cleanup path through `bad_fw` or `error_out`, ensuring partially allocated firmware state is released.

## Dependencies

The file depends on Linux firmware and device APIs: `request_firmware`, `release_firmware`, `dev_get_drvdata`, `dev_info`, `dev_err`, `dev_dbg`, allocation helpers, `PAGE_ALIGN`, `ALIGN`, `DIV_ROUND_UP`, and `struct_size`.

It includes `ipu3-css.h` for `struct imgu_css`, pipeline state, device pointer, firmware fields, and `IPU3_CSS_PIPE_ID_NUM`; `ipu3-css-fw.h` for firmware file structs and firmware names; and `ipu3-dmamap.h` for `imgu_dmamap_alloc` and `imgu_dmamap_free`.

It also depends on ABI constants and structures that arrive through the included headers, including `struct imgu_fw_info`, `struct imgu_fw_header`, `struct ipu3_uapi_obgrid_param`, `IMGU_OBGRID_TILE_SIZE`, `IPU3_UAPI_ISP_VEC_ELEMS`, `IPU3_UAPI_MAX_STRIPES`, `IMGU_ABI_FRAME_FORMAT_NUM`, and parameter class constants.

## Integration Points

This file is an initialization gate for the broader IPU3 CSS stack. Later CSS code depends on `css->fwp`, `css->fw_bl`, `css->fw_sp[]`, and `css->binary[]` being valid after `imgu_css_fw_init` succeeds.

The DMA mappings produced by `imgu_dmamap_alloc` give the IMGU device access to firmware blob contents. The firmware header and blob descriptors identify SP, SP1, bootloader, and ISP binaries used by pipeline setup and execution.

`imgu_css_fw_pipeline_params` integrates firmware parameter descriptors with driver-side parameter packing. It is the safety check between firmware-provided offsets/sizes and C definitions for ISP parameter blocks.

`imgu_css_fw_obgrid_size` integrates firmware binary capabilities with UAPI optical-black table sizing. It uses firmware internal dimensions and stripe count to size per-binary obgrid buffers.

## Risks

Firmware files are external binary input. The code performs many bounds checks, but any missing overflow check or incorrect size comparison could allow invalid offsets to be trusted. In particular, arithmetic such as `offset + size` must remain safe when modified.

The validation logic intentionally accepts multiple firmware filenames for compatibility. A system with an older fallback firmware may load successfully but expose different binary capabilities, so downstream code must keep using the validated capability fields rather than assuming one exact firmware image.

`imgu_css_fw_pipeline_params` returns `binary_params + par->offset` on a `void *`, relying on compiler-supported pointer arithmetic used in kernel code. Callers must pass the correct parameter-memory base for the selected class and memory, or the validated offset will still point into the wrong region.

Cleanup assumes `css->fwp` is valid when `css->binary` is non-null because it uses `css->fwp->file_header.binary_nr` to free mappings. Error paths preserve that ordering today, but future changes to allocation order should keep this invariant.

## Test/Build Signals

Build signals include successful compilation with the IPU3 CSS driver and no format or pointer warnings in the firmware validation code. Because this file uses firmware API, DMA-map helpers, and ABI structs together, compile failures often indicate header-contract drift.

Runtime success signals include `imgu_css_fw_init` returning zero, an info log reporting a loaded firmware version and binary count, required bootloader/SP/SP1 indices being found, debug logs for ISP binaries when dynamic debug is enabled, and no `invalid firmware binary` errors.

Failure-path tests should cover missing firmware names, malformed top-level header size, out-of-range program-name offsets, invalid blob section totals, out-of-range SP/bootloader MMIO offsets, invalid ISP format IDs, excessive stripe counts, invalid block dimensions, and DMA allocation failure. A practical hardware smoke test is start/stop streaming after firmware load, followed by cleanup without leaks or stale firmware pointers.
