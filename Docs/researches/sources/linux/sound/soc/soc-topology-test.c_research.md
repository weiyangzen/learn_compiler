# Research: sources/linux/sound/soc/soc-topology-test.c

## Purpose
`soc-topology-test.c` is a KUnit suite for the ASoC topology loader. It constructs minimal in-memory topology firmware images and fake ASoC card/component objects to validate parameter checking, header validation, simple manifest loading, PCM topology loading, and repeated component/card reload behavior.

## Important APIs/Data Structures
- `struct kunit_soc_component` bundles the KUnit test pointer, expected topology load result, fake component, fake card, and firmware blob.
- `tplg_tmpl_001` models a topology containing a manifest header and manifest.
- `tplg_tmpl_002` models a topology containing a manifest plus one PCM object.
- `d_probe()` loads topology during component probe with `snd_soc_tplg_component_load()`.
- `d_remove()` calls `snd_soc_tplg_component_remove()` and expects successful cleanup.
- The KUnit suite is named `snd_soc_tplg_test`.

## Control Flow
Each test allocates a fake component/card bundle, sets up a fake card with one dynamic DAI link using dummy CPU/codec components and a platform component named `sound-soc-topology-test`, then registers the card and/or component in the order required by the case. Component probe invokes the topology load path and compares the result with the case's expected value.

Negative tests override the probe path or firmware fields to verify `-EINVAL` for NULL component, NULL firmware, invalid magic, invalid ABI, invalid header size, and zero payload size. Positive tests load an empty manifest topology or a topology with one PCM definition. Reload tests repeat component registration/unregistration or card registration/unregistration 100 times to exercise dynamic object cleanup and lifecycle ordering.

## Dependencies
- KUnit core and KUnit device helpers.
- ASoC card, component, DAI link, dummy component, and topology loader APIs.
- Topology UAPI structures from `<sound/soc-topology.h>`.
- Firmware blob representation through `struct firmware`.

## Integration Points
- Directly exercises `snd_soc_tplg_component_load()` and `snd_soc_tplg_component_remove()` from `soc-topology.c`.
- The PCM template exercises topology-created FE DAI and DAI-link creation against the ASoC card runtime model.
- The fake platform component name must align with the DAI link platform component definition.

## Risks
- The suite validates only minimal manifest and PCM topologies; controls, widgets, graph routes, BE DAI configs, link configs, vendor data, and custom ops are not covered.
- Because topology loading occurs during component probe, test outcomes depend on ASoC registration ordering and probe timing.
- Repeated reload loops are useful for cleanup regressions but do not inspect every allocated object directly.
- The source contains a repeated KUnit expectation line in one negative test, which is harmless for semantics but should be noticed in review.

## Test/Build Signals
- Build requires KUnit and ASoC topology support.
- Passing output should show the `snd_soc_tplg_test` suite covering NULL argument cases, malformed empty topology cases, valid empty topology, valid PCM topology, and reload loops.
- Failures typically appear as mismatched topology load return values or nonzero cleanup return from `snd_soc_tplg_component_remove()`.
