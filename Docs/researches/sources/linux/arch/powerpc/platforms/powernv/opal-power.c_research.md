# Research: sources/linux/arch/powerpc/platforms/powernv/opal-power.c

## Purpose
`opal-power.c` handles OPAL shutdown, EPOW, and DPO power-control messages and maps them to orderly Linux poweroff/reboot actions.

## Important APIs/Data Structures
- `detect_epow()`: queries OPAL EPOW classes and filters out non-shutdown power-change subtypes.
- `poweroff_pending()`: boot-time check for already pending DPO/EPOW conditions.
- `opal_power_control_event()`: shared notifier callback for `OPAL_MSG_EPOW`, `OPAL_MSG_DPO`, and `OPAL_MSG_SHUTDOWN`.
- Three notifier blocks: `opal_epow_nb`, `opal_dpo_nb`, `opal_power_control_nb`.

## Control Flow
- `opal_power_control_init()` always registers the shutdown notifier.
- It then checks `/ibm,opal/epow`; only `ibm,opal-v3-epow` systems register EPOW/DPO notifiers.
- If support exists, boot-time code queries pending EPOW/DPO state and immediately triggers `orderly_poweroff(true)` if necessary.
- At runtime the notifier callback dispatches:
- `OPAL_MSG_EPOW` -> conditional poweroff after `detect_epow()`.
- `OPAL_MSG_DPO` -> immediate orderly poweroff.
- `OPAL_MSG_SHUTDOWN` -> decode type 0 as poweroff, type 1 as reboot.

## Dependencies
- OPAL message-notifier framework and EPOW/DPO firmware calls.
- Linux reboot/poweroff helpers and OF compatibility matching.

## Integration Points
- Initialized from `opal_init()` in `opal.c`.
- Depends on `opal_message_notifier_register()` from `opal.c`.
- Linux orderly shutdown infrastructure is the external consumer.

## Risks
- Message semantics are firmware-defined; unexpected shutdown subtype values only log errors.
- Boot-time `poweroff_pending()` can power the machine off during initialization if firmware reports latent events.
- The EPOW filter intentionally ignores some class bits, which is safe only if firmware semantics remain stable.

## Test/Build Signals
- Runtime logs indicate detection of OPAL EPOW/DPO support and pending events.
- Successful notifier registration is required; failures are logged but not fatal.
