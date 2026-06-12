# Research: sources/linux/drivers/media/platform/mediatek/mdp/mtk_mdp_m2m.h

## Purpose
Declares the legacy MDP mem2mem registration and context-state helper functions.

## Important APIs/Data Structures
Exposes `mtk_mdp_ctx_state_lock_set`, `mtk_mdp_register_m2m_device`, and `mtk_mdp_unregister_m2m_device`.

## Control Flow
No executable flow exists. Core probe calls register, remove calls unregister, and watchdog code sets context error state through the state helper.

## Dependencies
Relies on `struct mtk_mdp_ctx` and `struct mtk_mdp_dev` being declared by the including core header.

## Integration Points
Used by `mtk_mdp_core.c` to bind the mem2mem frontend to platform lifecycle.

## Risks
Only the state-set helper is exposed, not clear/test helpers, so callers outside m2m cannot recover a context from error state.

## Test/Build Signals
Compile coverage comes through core and m2m objects. Runtime probe should fail cleanly if mem2mem registration returns an error.
