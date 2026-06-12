# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw.h

## Purpose
Declares the public firmware abstraction used by MediaTek vcodec decoder and encoder code. It hides whether firmware communication is through legacy VPU APIs or the SCP remoteproc APIs.

## Important APIs/Data Structures
`enum mtk_vcodec_fw_type` distinguishes `VPU` and `SCP`; `enum mtk_vcodec_fw_use` distinguishes decoder and encoder users. `mtk_vcodec_ipi_handler` is the callback signature. Public function prototypes cover select, release, firmware load, capability query, DM address mapping, IPI registration, IPI send, and type query.

## Control Flow
Callers select a backend once during probe, store an opaque `struct mtk_vcodec_fw *`, then use the wrapper functions without branching on transport type.

## Dependencies
Includes Linux remoteproc/SCP headers and the MediaTek VPU header. It forward-declares decoder and encoder device structures.

## Integration Points
Included by the private firmware header and driver-private decoder/encoder headers. Decoder probe and codec interface layers use it to abstract firmware operations.

## Risks
Because `struct mtk_vcodec_fw` is opaque here, all lifetime and validity checks are pushed to implementation and callers. Backend-specific semantics differ: VPU send ignores the `wait` argument while SCP send uses it.

## Test/Build Signals
Build signal is consistent prototypes for common, SCP, and VPU firmware objects. Runtime signal is the same decoder code working with either devicetree `mediatek,vpu` or `mediatek,scp` firmware providers.
