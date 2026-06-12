# Research: sources/linux/sound/hda/codecs/side-codecs/cirrus_scodec_test.c

## Purpose
This file provides KUnit tests for the Cirrus side-codec speaker-ID helper. It builds faux devices and a synthetic GPIO chip to verify `cirrus_scodec_get_speaker_id()` across per-amplifier and shared-GPIO layouts.

## Important APIs/Data Structures
Important test structures are `struct cirrus_scodec_test_gpio`, which stores GPIO pin state and a copied `gpio_chip`, `struct cirrus_scodec_test_priv`, which stores faux amp/GPIO devices, and `struct cirrus_scodec_test_spkid_param`, which parameterizes amplifier count, GPIOs per amp, and GPIO sharing. Important helpers include `cirrus_scodec_test_gpio_probe()`, `cirrus_scodec_test_create_gpio()`, `cirrus_scodec_test_set_spkid_swnode()`, `cirrus_scodec_test_spkid_parse()`, and `cirrus_scodec_test_no_spkid()`.

## Control Flow
Each test allocates private state, creates a faux GPIO provider with a software node, and creates a faux amplifier device. Parameterized tests build `spk-id-gpios` software-node references according to the current case, vary synthetic pin states, call `cirrus_scodec_get_speaker_id()` for each amp, and expect the decoded value to match the bit pattern. A separate test verifies `-ENOENT` when no speaker-ID GPIOs are present. The KUnit suite registers through `kunit_test_suite()`.

## Dependencies
The file depends on KUnit, faux device support, devres, software nodes, GPIO driver APIs, pin config helpers, Linux module support, and `cirrus_scodec.h`. It imports the `SND_HDA_CIRRUS_SCODEC` namespace.

## Integration Points
The tests are built by `CONFIG_SND_HDA_CIRRUS_SCODEC_KUNIT_TEST` from the side-codecs Kconfig and Makefile. They validate the helper used by Cirrus side-codec drivers without requiring physical GPIO hardware.

## Risks
The synthetic GPIO model focuses on input reads and intentionally rejects output direction and set operations. It does not test the fixed unnamed GPIO path or invalid divisibility errors. The shared-GPIO cases rely on repeated software-node references, so future GPIO core behavior changes could affect the test setup.

## Test/Build Signals
Build signals include successful KUnit module compilation with GPIOLIB and the Cirrus helper library enabled. Test signals are the `snd-hda-cirrus-scodec-test` suite passing all parameterized speaker-ID cases plus the no-GPIO case.
