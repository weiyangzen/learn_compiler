# Research: sources/linux/drivers/gpu/drm/msm/hdmi/hdmi_hdcp.c

## Purpose
Implements HDMI HDCP 1.x authentication for the msm HDMI bridge. It manages transmitter AKSV retrieval from QFPROM, DDC exchanges with the sink or repeater, protected writes through Qualcomm SCM when TrustZone HDCP is available, interrupt-driven authentication results, and retry/reauthentication work.

## Important APIs and Data Structures
The main local state is `struct hdmi_hdcp_ctrl`, which owns the `struct hdmi` pointer, authentication retry count, TrustZone mode flag, HDCP state, auth/reauth work items, wait queue event bits, cached AKSV/BKSV values, repeater device count/depth, and KSV FIFO buffer. Public entry points are `msm_hdmi_hdcp_init()`, `msm_hdmi_hdcp_destroy()`, `msm_hdmi_hdcp_on()`, `msm_hdmi_hdcp_off()`, and `msm_hdmi_hdcp_irq()`. Internal helpers split the HDCP protocol into DDC read/write, AKSV validation, auth prepare, part I key exchange/R0 verification, repeater part II KSV/V processing, and failure cleanup.

## Control Flow
`msm_hdmi_hdcp_on()` clears HDMI encryption, resets event bits, moves to `HDCP_STATE_AUTHENTICATING`, and queues `hdcp_auth_work`. `msm_hdmi_hdcp_auth_work()` validates AKSV, configures DDC arbitration and HDCP registers, exchanges BCAPS/AKSV/An/BKSV with the sink, waits for R0 interrupt confirmation, enables encryption, and optionally performs repeater KSV FIFO/V' verification. Success calls `msm_hdmi_hdcp_auth_done()`; non-cancel failures call `msm_hdmi_hdcp_auth_fail()` and schedule reauthentication. IRQ handling acknowledges HDCP status bits and wakes the auth wait queue for success/failure, or queues reauth if an authenticated link fails. `msm_hdmi_hdcp_off()` aborts waits, cancels works synchronously, deauthenticates link0, disables HDCP, clears encryption, and restores HPD.

## Dependencies
This file depends on `hdmi.h` register helpers, the HDMI I2C adapter via `hdmi->i2c`, workqueue infrastructure via `hdmi->workq`, `hdmi->reg_lock` and state fields, QFPROM access through `hdmi_qfprom_read()`, and Qualcomm SCM through `<linux/firmware/qcom/qcom_scm.h>`. It also uses I2C core, wait queues, bit operations, spinlocks, and DDC/HDCP register definitions from generated headers included by `hdmi.h`.

## Integration Points
The HDMI bridge calls `msm_hdmi_hdcp_on()` and `msm_hdmi_hdcp_off()` around link enable/disable, and the HDMI interrupt path calls `msm_hdmi_hdcp_irq()`. The DDC transfers go through the HDMI I2C adapter implemented in `hdmi_i2c.c`. SCM-protected register writes integrate with secure firmware for platforms requiring TrustZone mediation. HPD is toggled during off/reauth to reset cipher readiness.

## Risks
The authentication flow is timing sensitive and depends on sleeps canceled by event bits; missed wakeups or stale event state could stall or falsely fail authentication. DDC retry and hardware cleanup paths are critical for flaky sinks. The KSV FIFO size assumes HDCP's 127-device bound and calculates bytes from sink-provided `dev_count`; BSTATUS validation must remain strict. Register writes are split between direct MMIO and SCM, so offset/physical-address assumptions are security relevant. `msm_hdmi_hdcp_hw_ddc_clean()` has subtle readiness logic that should be treated carefully if modified.

## Test and Build Signals
Build coverage requires `CONFIG_DRM_MSM_HDMI` and platforms exposing QFPROM/SCM symbols. Runtime signals include successful `AUTH_SUCCESS_INT`, `Authentication Part I successful`, no repeated reauth aborts, and DDC status remaining clear. Useful failure tests include invalid AKSV/BKSV weights, sink DDC NACKs, repeater max-device/max-cascade errors, R0 timeout, V match timeout, and off-path cancellation while auth work is sleeping.
