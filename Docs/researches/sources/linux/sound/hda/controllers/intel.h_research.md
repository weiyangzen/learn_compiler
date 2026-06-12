# Research: sources/linux/sound/hda/controllers/intel.h

## Purpose
This header defines the Intel PCI driver's private wrapper around the shared `struct azx` controller object. It centralizes delayed probe, pending IRQ, card-list, vga_switcheroo, and runtime state used by `intel.c`.

## Important APIs/Data Structures
- `struct hda_intel` embeds `struct azx chip` as its first major member.
- `irq_pending_work` services deferred PCM period handling when interrupt timing is too early.
- `probe_wait` and `probe_work` coordinate asynchronous controller/codec initialization.
- `list` links active cards for module-parameter power-save updates.
- Bitfields track IRQ warning, probe continuation, runtime PM disabling, vga_switcheroo state, failed init, freed resources, and i915 power requirements.
- `probe_retry` counts delayed codec-configuration retries.

## Control Flow
The header does not implement control flow, but its fields drive major paths in `intel.c`: probe schedules `probe_work` and completes `probe_wait`; PM and teardown consult `init_failed`, `probe_continued`, `freed`, and `runtime_pm_disabled`; IRQ handling schedules `irq_pending_work`; and power-save parameter updates iterate the linked `list`.

## Dependencies
It includes `hda_controller.h`, which supplies `struct azx` and shared controller declarations. The structure also relies on kernel workqueue, completion, and list types made available through the included controller/common headers.

## Integration Points
`intel.c` obtains `struct hda_intel` from `struct azx` with `container_of()`. The vga_switcheroo and i915 integration paths use the extra flags to decide whether display power must be held or whether devices must be unlocked during teardown. The module parameter setter uses the card list stored here to apply power-save changes to already-probed cards.

## Risks
Because the wrapper is recovered through `container_of(chip, struct hda_intel, chip)`, the embedded `chip` field must remain valid for the lifetime of the wrapper. State flags protect asynchronous teardown; missing updates can cause double free, late work execution, or incomplete probe waits. `probe_retry` directly controls retry duration and should remain synchronized with retry scheduling in `intel.c`.

## Test/Build Signals
Successful compilation of `intel.c` is the main signal. Runtime signals include delayed probe completion, safe removal during pending probe, power-save parameter propagation across card list entries, and absence of use-after-free symptoms when probe fails or vga_switcheroo disables initialization.
