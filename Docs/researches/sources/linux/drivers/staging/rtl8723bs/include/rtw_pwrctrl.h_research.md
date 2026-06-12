# Research: sources/linux/drivers/staging/rtl8723bs/include/rtw_pwrctrl.h

## Purpose
Defines driver power-control state, power-save modes, RF power states, IPS/LPS policy flags, deny reasons, and APIs for entering/leaving power-save states.

## Important APIs/Data Structures
Constants define alive bits (`XMIT_ALIVE`, `CMD_ALIVE`, `BTCOEX_ALIVE`), PS modes, firmware power state bits (`PS_DPS`, `PS_RF_OFF`, `PS_ALL_ON`, `PS_ST_ACTIVE`, `PS_ACK`, `PS_TOGGLE`), RF off levels, IPS modes, and `enum ps_deny_reason`. `struct reportpwrstate_parm` carries firmware CPWM reports. `struct pwrctrl_priv` stores RPWM/CPWM state, power mode, alive tasks, work/timers, RF-off reasons, IPS/LPS settings, suspend/autopm flags, WoWLAN flags, power-state check timer, RF state, and BB register backups. APIs initialize/free power control, register task/TX/CMD alive state, handle CPWM interrupt, enter/leave IPS/LPS, process power state, wake the device, set IPS/LPS policy, and manage PS deny bits.

## Control Flow
Policy code denies or permits power save, tracks active tasks, requests firmware power state through RPWM, receives CPWM reports, enters IPS when idle, enters LPS while associated, and wakes on traffic, commands, scans, management TX, suspend/resume, or explicit wake calls.

## Dependencies
Includes `<linux/mutex.h>` and uses timers, work structs, adapter type, and `BIT*` macros.

## Integration Points
Connects MLME traffic state, command/TX liveness, BT coexistence, HAL H2C power commands, SDIO power registers, and OS suspend/resume paths.

## Risks
Power state races can break TX/RX or command handling. `ps_deny` requires locked access through helpers. Firmware and driver RPWM/CPWM toggles must stay synchronized. Suspend and WoWLAN state increases complexity.

## Test/Build Signals
Runtime signals include clean IPS enter/leave, LPS enter/leave under traffic, successful wake before I/O, suspend/resume, CPWM interrupt handling, and no stuck RF-off states.
