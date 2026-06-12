# Research: sources/linux/drivers/media/platform/mediatek/vcodec/common/mtk_vcodec_fw_priv.h

## Purpose
Defines the private firmware abstraction internals: the concrete firmware object, backend operation table, and conditional backend initializer declarations/stubs.

## Important APIs/Data Structures
`struct mtk_vcodec_fw` stores backend type, ops pointer, VPU platform device, SCP handle, and decoder/encoder use. `struct mtk_vcodec_fw_ops` contains callbacks for load, capability queries, DM mapping, IPI register/send, and release. Backend initializers are `mtk_vcodec_fw_vpu_init` and `mtk_vcodec_fw_scp_init` when enabled.

## Control Flow
The common wrapper in `mtk_vcodec_fw.c` selects an initializer. If a backend config is disabled, the inline initializer returns `ERR_PTR(-ENODEV)`, keeping the selection logic compiled while preventing unsupported runtime use.

## Dependencies
Includes the public firmware header and forward-declares decoder/encoder devices. Conditional compilation depends on `CONFIG_VIDEO_MEDIATEK_VCODEC_VPU` and `CONFIG_VIDEO_MEDIATEK_VCODEC_SCP`.

## Integration Points
Included by `mtk_vcodec_fw.c`, `mtk_vcodec_fw_scp.c`, `mtk_vcodec_fw_vpu.c`, and decoder/encoder private headers. It is the shared contract all backend implementations must satisfy.

## Risks
The object is devm-allocated by backends but release callbacks also drop external firmware references; callers must invoke release at the correct driver remove path. Operation table mismatches cause runtime null dereferences because wrappers do not validate callbacks.

## Test/Build Signals
Build signals include backend objects compiling only when configs are enabled and inline stubs satisfying references otherwise. Runtime signal is `mtk_vcodec_fw_get_type` returning the selected backend and all wrapper calls dispatching through the expected ops table.
