# Research: sources/linux/drivers/comedi/drivers/ni_routing/ni_device_routes/all.h

## Purpose

`all.h` is the aggregate extern declaration header for every generated NI board route table. It allows one include to make all known `struct ni_device_routes` definitions visible to registry-building code and any other code that needs named board-route symbols.

## Important APIs/data structures

- The file exports a flat list of `extern struct ni_device_routes ...;` declarations, one per board.
- It includes `../ni_device_routes.h`, which in turn brings in the shared route-data definitions from `ni_routes.h`.
- The declarations cover several PCI, PXI, and PXIe families, including boards that are not present in the local work item such as `ni_pxie_6535_device_routes` and `ni_pxie_6738_device_routes`.

## Control flow

There is no runtime behavior, but the compile-time flow is important. A consumer includes `all.h`, gains visibility of every generated board object, and can then populate registries or reference specific board tables by symbol. This header is also generated, so the supported maintenance loop is: regenerate extern declarations when the set of per-board source files changes, then rebuild the registry or any dependent code.

## Dependencies

- `../ni_device_routes.h` for `struct ni_device_routes`.
- Every per-board generated `.c` file that defines the declared symbols.
- The generator under `comedi/drivers/ni_routing/tools`, as stated by the file banner.

## Integration points

- `ni_device_routes.c` depends on this header to build the master `ni_device_routes_list`.
- Per-board source files include `all.h` alongside `../ni_device_routes.h`, which means the board definitions are built in an environment that already knows about sibling board symbols.
- The header implicitly defines the universe of route-capable boards that the generator knows about, even if not every declaration is consumed by the current registry.

## Risks

- The header can diverge from the registry file. A board may be declared here yet never added to `ni_device_routes_list`, creating dead but linkable data.
- Conversely, if a declaration is removed or renamed without synchronizing the registry, compile failures follow immediately.
- Because this file is generated, manual cleanup of stale externs is unreliable unless the generation inputs are also fixed.

## Test/build signals

- This header is purely structural, so compile and link coverage are the most meaningful signals.
- The generated-file notice is an explicit process signal: testing should verify regeneration output, not only the final compiled state.
- A quick consistency check is whether every symbol referenced by `ni_device_routes.c` appears here and every declaration here has a matching object file in the build.
