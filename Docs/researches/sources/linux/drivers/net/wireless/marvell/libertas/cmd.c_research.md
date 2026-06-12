# Research: sources/linux/drivers/net/wireless/marvell/libertas/cmd.c

## Purpose
This file implements Libertas firmware command construction, command queueing, synchronous/asynchronous submission, completion, command-buffer management, and helpers for hardware spec, power save, sleep, radio, channel, RSSI, SNMP, regulatory, and register access commands.

## Important APIs/Data Structures
Public APIs include `lbs_cmd_copyback()`, `lbs_update_hw_spec()`, `lbs_host_sleep_cfg()`, `lbs_set_ps_mode()`, `lbs_cmd_802_11_sleep_params()`, `lbs_set_deep_sleep()`, `lbs_set_host_sleep()`, `lbs_set_snmp_mib()`, `lbs_get_tx_power()`, `lbs_set_monitor_mode()`, `lbs_update_channel()`, `lbs_set_channel()`, `lbs_get_rssi()`, `lbs_set_11d_domain_info()`, `lbs_get_reg()`, `lbs_set_reg()`, command buffer allocation/free, `lbs_execute_next_command()`, completion helpers, `lbs_set_radio()`, `lbs_set_mac_control*()`, `lbs_ps_confirm_sleep()`, `__lbs_cmd_async()`, `lbs_cmd_async()`, and `__lbs_cmd()`. The key queue unit is `struct cmd_ctrl_node`.

## Control Flow
Callers submit commands through `__lbs_cmd_async()` or `__lbs_cmd()`. A free command node is filled, queued on `cmdpendingq`, and the main thread is woken. `lbs_execute_next_command()` enforces power-save rules, may queue/issue exit-PS commands first, removes the next pending node, and calls `lbs_submit_command()`. Submission assigns a sequence number, sends through `priv->hw_host_to_card()`, and starts a timeout timer. Completion wakes waiters, invokes callbacks through response processing, and returns nodes to `cmdfreeq`.

## Dependencies
The command engine depends on `lbs_private` state, firmware command layouts from `host.h`, bus-provided `hw_host_to_card`, kernel lists, wait queues, timers, spinlocks, cfg80211 regulatory data, and kfifo state for sleep confirmation decisions.

## Integration Points
`cfg.c` uses channel, radio, key-adjacent MAC control, RSSI, 11d, and power-save helpers. `debugfs.c` uses sleep, host sleep, event subscription through generic commands, and register helpers. `ethtool.c` sends EEPROM commands via the sync command macro. `cmdresp.c` completes commands and drives PS state transitions.

## Risks
Power-save gating is complex: commands may be delayed, ignored, or trigger exit-PS depending on `psstate` and command type. Synchronous commands sleep uninterruptibly. Command buffers are finite (`LBS_NUM_CMD_BUFFERS`) and reused, so callback lifetime and cleanup paths must be exact. Hardware failures must reset `dnld_sent` and complete commands to avoid deadlock.

## Test/Build Signals
Signals include command queue allocation/free without leaks, ordered sequence numbers, timeout behavior for scan/associate versus normal commands, successful RSSI/channel/radio/register operations, stable PS enter/exit transitions, host/deep sleep wakeups, and no stuck `cur_cmd` or pending queue during stress.
