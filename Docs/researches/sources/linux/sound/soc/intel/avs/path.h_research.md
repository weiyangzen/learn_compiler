# Research: sources/linux/sound/soc/intel/avs/path.h

## Purpose
`path.h` declares the live AVS path model and the public path-control API used by PCM and control code. It describes how instantiated paths contain pipelines, modules, bindings, conditional relationships, ownership links, and device-global list nodes.

## Important APIs/data structures
- `struct avs_path` stores DMA ID, firmware pipeline state, pipeline list, conditional source/sink lists, conditional back-pointers, topology template pointer, owning `avs_dev`, and global path-list node.
- `struct avs_path_pipeline` stores firmware pipeline instance ID, module list, explicit binding list, topology pipeline pointer, owning path, and path-local node.
- `struct avs_path_module` stores firmware module type ID, instance ID, gateway attributes, topology module pointer, owning pipeline, and node.
- `struct avs_path_binding` stores resolved source/sink module pointers, pins, topology binding pointer, owning pipeline, and node.
- Public APIs cover create/free, bind/unbind, reset/pause/run, hardware constraint derivation, and peakvol volume/mute updates.

## Control flow
- The header establishes ownership and list topology used by `path.c`: a path owns pipelines, pipelines own modules and bindings, bindings point at modules, and conditional paths link two normal paths.
- PCM code creates a path from a topology template plus FE/BE hardware params, then drives state through prepare and trigger callbacks.
- Controls call the peakvol helpers after resolving a live module from path/control context.

## Dependencies
- Includes `<linux/list.h>`, `avs.h`, and `topology.h`.
- Types in prototypes depend on ALSA PCM params, ASoC controls, and topology definitions through included headers.

## Integration points
- `pcm.c` stores `struct avs_path *` in per-stream `avs_dma_data` and calls all lifecycle functions.
- `path.c` implements every declared function and fills every declared runtime struct.
- `control.c` and topology-derived mixer private data integrate through `avs_peakvol_set_volume()` and `avs_peakvol_set_mute()`.

## Risks
- The structs expose list and owner fields used internally; misuse outside `path.c` could corrupt global path management.
- State is stored once per path even though a path may contain multiple pipelines; partial transition failures set the whole path invalid.
- Conditional-path fields are embedded in the same object type as normal paths, increasing the need for disciplined list initialization and cleanup.

## Test/build signals
- Build failures quickly reveal stale prototypes because `pcm.c`, `path.c`, and control code use this header directly.
- Runtime path lifecycle tests should not leave entries on `adev->path_list` after `avs_path_free()`.
- Mixer control tests should validate peakvol helper availability for both per-channel and all-channel controls.
