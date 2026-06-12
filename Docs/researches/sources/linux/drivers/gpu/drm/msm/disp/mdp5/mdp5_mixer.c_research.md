# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp5/mdp5_mixer.c

## Purpose
`mdp5_mixer.c` manages dynamic assignment of MDP5 layer mixers to DRM CRTCs. It allocates mixer descriptors from hardware configuration and updates the shared MDP5 atomic global state so CRTCs can reserve display-capable or paired layer mixers, including source-split right-side mixers.

## Important APIs/Data Structures
The exported APIs are `mdp5_mixer_init()`, `mdp5_mixer_assign()`, and `mdp5_mixer_release()`. The file uses `struct mdp5_hw_mixer` from the header to represent an LM instance with caps, ping-pong, DSPP, and flush mask. It updates `struct mdp5_hw_mixer_state`, specifically `hwmixer_to_crtc[]`. The local `lm_right_pair[]` table and `get_right_pair_idx()` encode valid source-split LM pairings.

## Control Flow
Initialization allocates a devm-managed mixer, assigns its name, LM id, caps, ping-pong id, DSPP id, and CTL flush mask. Assignment obtains the atomic global state, scans all mixers, skips mixers already owned by a different CRTC or lacking requested caps, optionally finds an unused paired right mixer, and prefers pair-capable LMs when choosing a left mixer. It then records left and optional right mixer ownership in the new global state. Release obtains the global state, validates that the mixer is currently assigned, logs the release, and clears its owner.

## Dependencies
The file depends on `mdp5_kms.h`, which supplies MDP5 state, CTL flush-mask helpers, DRM atomic state, and logging macros. It relies on hardware configuration passed through `struct mdp5_lm_instance`, and on the global private-object state created by `mdp5_kms.c`.

## Integration Points
CRTC atomic check/configuration code requests mixers through `mdp5_mixer_assign()` when building a pipeline and releases them through `mdp5_mixer_release()` when pipeline resources change. The chosen mixer and optional right mixer become part of `struct mdp5_pipeline`, and their flush masks are later committed through CTL programming.

## Risks
The right-pair table is hard-coded for currently supported combinations, so new hardware with different pair topology needs updates. Assignment may return `-EINVAL` if a right-pair request is made for an unpairable LM, and `-ENOMEM` when no mixer satisfies caps even if the error is resource exhaustion rather than memory allocation. The "prefer pair-able" heuristic can still produce assignment sequences that require full modesets.

## Test/Build Signals
Useful runtime signals include successful source-split modes on LM0/LM1 and LM2/LM5 pairs, proper rejection of unavailable right mixers, and stable atomic-state dumps showing mixer-to-CRTC ownership. Build coverage depends on MDP5 layer mixer configuration structures and CTL flush-mask definitions.
