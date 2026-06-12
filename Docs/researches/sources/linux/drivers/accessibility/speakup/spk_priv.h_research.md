# Research: sources/linux/drivers/accessibility/speakup/spk_priv.h

## Purpose
- Declares private Speakup-internal helpers and symbols that are meant for cooperation between the core module, transport backends, and synth drivers rather than for external consumers.
- It is the main internal companion to the more public `speakup.h` header.

## Important APIs/Data Structures
- Important declarations include the serial and tty transport lifecycle helpers, speech-buffer helpers such as `synth_buffer_getc()` and `synth_buffer_skip_nonlatin1()`, variable lookups, flush/catch-up helpers, region-management helpers, `synth_add()`/`synth_remove()`, and `synth_current()`.
- The header also defines internal constants such as `SYNTH_CHECK`, `KT_SPKUP`, `SPK_SYNTH_TIMEOUT`, `SYNTH_DEFAULT_DEV`, and `SYNTH_DEFAULT_SER`, and exposes the global `speakup_info` plus the shared `spk_serial_io_ops` and `spk_ttyio_ops` objects.

## Control Flow
- The header has no runtime control flow, but it encodes much of the subsystem layering by separating internal helpers from the public declarations in `speakup.h`.
- Synth drivers compile these declarations into their probe, catch-up, and sysfs attribute paths, so the header effectively controls which services are considered reusable infrastructure.

## Dependencies
- Depends on `spk_types.h` and `spk_priv_keyinfo.h`, and on the rest of the subsystem providing the declared symbols.
- Several prototypes here are only valid while the core module is initialized and the current synth descriptor is consistent with the global state managed by `main.c`.

## Integration Points
- Most synth modules in this directory include `spk_priv.h`, so it is the practical glue layer that lets device drivers share buffer management, region handling, generic catch-up, and transport backends.
- It also defines the check value that `synth_add()` uses to sanity-check `spk_synth` descriptors before registration.

## Risks
- Because the header is private and broad, it is easy for cross-file dependencies to accrete here until transport, core, and synth code all depend on subtle behaviors that are not documented anywhere else.
- Changes to constants such as `SYNTH_CHECK` or to helper signatures ripple widely through the directory and can break driver registration or speech-thread behavior.

## Test/Build Signals
- Build confidence comes from the whole `speakup` directory compiling against these declarations without duplicate or missing symbol problems.
- Runtime validation is indirect: registration, buffer draining, transport setup, and sysfs attributes all depend on the internal helpers declared here being implemented consistently.
