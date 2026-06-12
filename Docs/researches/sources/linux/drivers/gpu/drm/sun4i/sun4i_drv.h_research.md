# Research: sources/linux/drivers/gpu/drm/sun4i/sun4i_drv.h

## Purpose
`sun4i_drv.h` defines the private top-level state for the sun4i DRM master driver.

## Important APIs/Data Structures
`struct sun4i_drv` contains three lists: `engine_list`, `frontend_list`, and `tcon_list`. These lists collect component instances during bind so pipeline pieces can discover each other.

## Control Flow
`sun4i_drv.c` allocates this structure as `drm->dev_private` and initializes the lists before binding components. Backend and frontend bind paths add their objects to the appropriate lists, while TCON code uses the TCON list similarly outside this subset.

## Dependencies
The header includes Linux clock, list, and regmap headers, although this specific structure only needs list heads. It is included by multiple sun4i component files to access the shared driver-private state.

## Integration Points
The lists form the loose coupling mechanism between component drivers. For example, `sun4i_backend.c` searches `frontend_list` to find the frontend connected to a backend through OF graph.

## Risks
The shared lists rely on component bind ordering and correct removal in unbind paths. Missing list deletion can leave stale component references across bind/unbind cycles.

## Test/Build Signals
Compile-time validation is simple inclusion by the DRM master and components. Runtime validation is successful component discovery, especially backend-to-frontend matching and CRTC/TCON creation in multi-pipeline systems.
