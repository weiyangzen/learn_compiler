# Research: sources/linux/drivers/media/platform/mediatek/mdp3/mtk-mdp3-regs.h

## Purpose
Defines the MDP3 native color encoding, format descriptors, frame limits, stream types, crop/frame state, and public helper declarations used by the mem2mem and firmware-parameter paths.

## Important APIs/Data Structures
`MDP_COLOR` packs compression, bit depth, plane count, subsampling, group, swap, and hardware ID into `enum mdp_color`. Accessor macros and inline helpers report RGB/YUV, plane count, block mode, UV coplane, and minimum strides/sizes. Key data structures are `struct mdp_format`, `struct mdp_limit`, `enum mdp_stream_type`, `struct mdp_crop`, `struct mdp_frame`, and `struct mdp_frameparam`.

## Control Flow
The header defines the state machine inputs used by m2m contexts: `MDP_VPU_INIT` and `MDP_M2M_CTX_ERROR` bits, one output frame, up to `MDP_MAX_CAPTURES` capture frames, colorimetry, stream type, limits, and frame number. Helpers in `regs.c` operate on these structures to prepare VPU messages.

## Dependencies
Includes V4L2 and vb2 core headers plus `mtk-img-ipi.h`. It references `IMG_MAX_HW_OUTPUTS` through MDP3 image IPI definitions and forward-declares `struct mdp_dev` for helper APIs.

## Integration Points
Consumed by `mtk-mdp3-m2m.h/.c` for context state, by `mtk-mdp3-regs.c` for implementation, and by command/VPU code through the `img_input`/`img_output` payloads derived from these frame descriptors.

## Risks
The packed color encoding is dense and easy to break by changing bit positions. Format descriptors must be consistent with V4L2 fourcc tables in platform data. Inline minimum-size helpers are hardware assumptions; mismatches can cause DMA overrun or firmware rejection.

## Test/Build Signals
Build signals come from all MDP3 sources that include the header. Runtime signals are correct enumerated formats, correct plane count and buffer sizes in V4L2 ioctls, and firmware acceptance of generated color and plane descriptors.
