# Research: sources/linux/drivers/gpu/drm/vmwgfx/device_include/svga3d_dx.h

## Purpose
This header defines SVGA3D DX10/DX11 command payloads, state objects, view descriptors, shader records, context MOB layouts, and limits for DirectX-style virtual GPU operation.

## Important APIs/data structures
- Constants define shader-resource, render-target, depth-stencil, UAV, sampler, vertex-buffer, constant-buffer, viewport, scissor, stream-output, and class-instance limits.
- Command structs cover DX context lifecycle, shader resources, samplers, draw/dispatch, input assembly, render targets, blend/depth/rasterizer state, queries, stream output, clears, copies, transfers, views, shaders, COTables, and staging copies.
- COTable entry structs describe host-tracked objects such as SRV, RTV, DSV, UAV, element layout, blend state, depth-stencil state, rasterizer state, sampler, shader, query, and stream output.
- `SVGADXContextMobFormat` and `SVGADXShaderIfaceMobFormat` define memory object layouts used to bind and preserve DX context state.

## Control flow
The header has no runtime control flow. Driver code emits packed command structs into SVGA command buffers and binds MOB/COTable storage whose layout matches the structures here. Count-bearing commands expect variable trailing arrays supplied by the caller.

## Dependencies
It includes `svga_reg.h`, `svga3d_limits.h`, and `svga3d_types.h`. It depends on shared surface formats, resource types, query types, rectangles, MOB IDs, COTable and OTable type enums, and SVGA maximum constants.

## Integration points
vmwgfx context, shader, cotable, stream-output, validation, and execbuf paths consume these definitions when accepting userspace DX commands and translating them to host-visible SVGA command streams.

## Risks
The structs are packed ABI definitions; field duplication or reserved padding must not be casually changed. Capability-gated variants such as UAVs, staging copies, shader interfaces, and SM5 features must only be used when corresponding caps are present. The context MOB layout is large and tightly coupled to host parsing.

## Test/build signals
Build coverage is through `svga3d_reg.h` and vmwgfx DX code. Runtime signals include successful DX context creation, COTable binding, shader/resource/view lifecycle tests, draw and dispatch command acceptance, and validation rejecting commands that exceed the declared limits.
