# Research: sources/linux/drivers/gpu/drm/msm/disp/mdp_kms.c

## Purpose
`mdp_kms.c` provides common IRQ registration, dispatch, vblank-mask aggregation, and synchronous wait helpers for MDP-based MSM KMS implementations. It keeps transient internal IRQ handlers separate from DRM vblank enablement while programming the hardware interrupt mask through the implementation callback.

## Important APIs/Data Structures
The file defines a local `struct mdp_irq_wait` wrapper for one-shot waits, a global wait queue, and a global spinlock protecting IRQ lists and mask state. Public APIs are `mdp_irq_update()`, `mdp_dispatch_irqs()`, `mdp_update_vblank_mask()`, `mdp_irq_wait()`, `mdp_irq_register()`, and `mdp_irq_unregister()`. The core data structure is `struct mdp_irq` declared in `mdp_kms.h`.

## Control Flow
`update_irq()` computes the desired mask from `mdp_kms->vblank_mask` plus all registered handler masks, calls `set_irqmask()`, and stores the current mask. Registration and unregistration update the list under lock and defer hardware-mask updates while dispatch is in progress. Dispatch marks `in_irq`, walks registered handlers whose masks match the interrupt status, drops the lock while invoking each callback, then recomputes the mask. `mdp_irq_wait()` registers a temporary handler, waits up to 100 ms for its callback to decrement a counter, and unregisters it.

## Dependencies
This file depends on Linux wait queues, spinlocks, lists, and jiffies helpers through included MSM/MDP headers. It requires each concrete MDP implementation to provide `mdp_kms_funcs.set_irqmask`.

## Integration Points
MDP5 IRQ handling calls `mdp_dispatch_irqs()` after reading hardware status. CRTC/vblank code uses `mdp_update_vblank_mask()` to add or remove vblank IRQ bits. Internal setup and commit paths can register `struct mdp_irq` handlers or use `mdp_irq_wait()` for transient synchronization.

## Risks
The spinlock and dispatch lock drop/reacquire pattern allows callbacks to register/unregister handlers, but list mutation must stay disciplined. The global `list_lock` and wait queue are shared across instances, which assumes limited MDP instance concurrency. `mdp_irq_wait()` ignores timeout result and always unregisters, so callers cannot directly distinguish a delivered IRQ from timeout.

## Test/Build Signals
Runtime signals include correct IRQ mask programming as vblank users and transient handlers come and go, no list corruption during nested register/unregister, and no lost vblank delivery after dispatch. Build signals include concrete implementations providing `set_irqmask()`.
