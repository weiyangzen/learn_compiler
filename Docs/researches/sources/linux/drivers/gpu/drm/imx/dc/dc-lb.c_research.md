# Research: sources/linux/drivers/gpu/drm/imx/dc/dc-lb.c

## Purpose
This file implements the LayerBlend component, which combines a primary input and secondary fetch-unit input and routes the result toward an external destination.

## Important APIs/Data Structures
- `struct dc_lb` from `dc-pe.h` stores device, PEC/config regmaps, ID, and link ID.
- Public APIs select primary/secondary sources, control PEC clocking, mode, output position, ID, link ID, and initialization.
- Register definitions cover dynamic source selection, shadow controls, blend mode/control, and position.
- Blend function enum configures opaque secondary color blending over primary.

## Control Flow
Bind maps PEC and config resources, creates regmaps, resolves layerblend ID, computes link ID, and stores the component. Initialization clears source selections, disables PEC clock, selects both shadow controls, programs blend control, and enables shadowing. Plane atomic update selects constant frame as primary, fetch unit as secondary, sets blend mode, position, and automatic clocking, then points the content external destination at the layerblend link.

## Dependencies
- Linux bitfield, component, platform, and regmap helpers.
- DRM blend alpha constants.
- `dc-drv.h` and `dc-pe.h` for aggregate storage and link IDs.

## Integration Points
- Primary planes use a layerblend to combine a constant frame background with fetched framebuffer pixels.
- Fetch-unit disable neutralizes the attached layerblend through shared fetch-unit code.
- External destination source selection consumes layerblend link IDs.

## Risks
- Primary input selection restricts chaining based on layerblend ID; invalid selections only warn.
- Secondary selection is limited to FetchWarp2 and FetchLayer0.
- Hard-coded opaque blending limits broader alpha/composition support.

## Test/Build Signals
- Component bind catches missing resources or unknown instance IDs.
- Plane updates log selected LayerBlend IDs and warn on invalid selections.
