# Research: sources/linux/drivers/scsi/isci/unsolicited_frame_control.c

## Purpose
Constructs and manages ISCI unsolicited frame buffers, headers, and hardware address-table state used by the SCU controller to DMA unsolicited SAS/SATA frames.

## Important APIs/Data Structures
The file implements `sci_unsolicited_frame_control_construct`, `sci_unsolicited_frame_control_get_header`, `sci_unsolicited_frame_control_get_buffer`, and `sci_unsolicited_frame_control_release_frame`. It operates on `struct sci_unsolicited_frame_control`, `struct sci_unsolicited_frame`, and SCU constants such as `SCU_MAX_UNSOLICITED_FRAMES`, `SCU_UNSOLICITED_FRAME_BUFFER_SIZE`, `SCI_UFI_BUF_SIZE`, and `SCI_UFI_HDR_SIZE`.

## Control Flow
Construction divides the host's preallocated UF DMA area into payload buffers, header table, and address table. Each frame entry receives a DMA address, virtual buffer pointer, header pointer, and `UNSOLICITED_FRAME_EMPTY` state. Header and buffer accessors validate the frame index and return pointers. Releasing a frame marks it released, advances the software get pointer only when all earlier frames have also been released, clears released frames back to empty, toggles the cycle bit at wrap, and returns whether hardware can be updated.

## Dependencies
Depends on ISCI host allocation fields (`ufi_dma`, `ufi_buf`), unsolicited-frame definitions in the paired header, controller register macros in `registers.h`, Linux DMA address handling, and `lower_32_bits`/`upper_32_bits`.

## Integration Points
The host/controller setup path calls construct before programming SCU UF registers. Frame consumers use the accessors to inspect headers/payloads and call release when processing completes; the returned get pointer value is intended for controller queue progress.

## Risks
The release path relies on ordered frame retirement; out-of-order consumers leave frames in `RELEASED` until earlier frames complete. Incorrect DMA layout sizing or alignment would corrupt headers/address-table data. The NULL-address skip loop and `BUG_ON` assume the final programmed queue entry is valid.

## Test/Build Signals
Build with the ISCI driver. Validate DMA layout addresses, all frame states after construction, invalid index failures, in-order and out-of-order release behavior, cycle-bit wrap handling, and hardware queue get-pointer updates after release.
