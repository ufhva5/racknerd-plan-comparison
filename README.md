# RackNerd specials: which plan is cheapest right now, what renewal costs, and the RAM tier most people get wrong (all 9 live plans compared)

RackNerd specials are currently split across two price lists. The standing lineup on the official specials page starts at **$21.99/year** for a 1 GB KVM VPS. A batch left over from the Black Friday run starts at **$15.98/year** for the same 1 GB, and that batch was still listed as available on December 1. Both lists renew at the rate you sign up at, so year two costs what year one did.

Below are all nine plans currently on sale, the spec gaps that decide which one fits, and the RAM limits on the one-click apps inside ctrl. That last part is where people most often buy one tier too small and find out after deployment.

**Quick pick, if you already know your workload:**

- A blog, a VPN endpoint, a small Docker host, n8n or Coolify: **1 GB at $15.98/year**, or 2.5 GB at $27.98/year if you want headroom
- Ollama, AnythingLLM, Hermes Agent or LibreChat: **4 GB at $47.98/year**, the cheapest tier that clears their 4 GB floor
- OpenClaw: **8 GB at $119.99/year**, the only tier that meets its stated 8 GB requirement

👉 [Start with the 1 GB plan at $15.98/year](https://my.racknerd.com/cart.php?a=add&pid=968&aff=22782)

## The two price lists, side by side

The cheaper list is the Black Friday batch. It is a separate set of SKUs from the standing specials, priced lower and marked as limited stock. Treat it as an active promotion rather than the everyday catalog, and confirm the price on the checkout page before you pay.

| Plan | RAM / vCPU | SSD | Monthly transfer | Annual price |
| --- | --- | --- | --- | --- |
| 1 GB KVM VPS | 1 GB / 1 | 20 GB | 3 TB | **$15.98/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=968&aff=22782) |
| 2.5 GB KVM VPS | 2.5 GB / 2 | 30 GB | 6 TB | **$27.98/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=969&aff=22782) |
| 4 GB KVM VPS | 4 GB / 4 | 60 GB | 10 TB | **$47.98/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=970&aff=22782) |
| 6 GB KVM VPS | 6 GB / 6 | 85 GB | 15 TB | **$74.98/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=971&aff=22782) |

The standing specials are always on the page, at higher prices and slightly different specs:

| Plan | RAM / vCPU | SSD | Monthly transfer | Annual price |
| --- | --- | --- | --- | --- |
| 1 GB KVM VPS | 1 GB / 1 | 20 GB | 3 TB | **$21.99/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=952&aff=22782) |
| 2 GB KVM VPS | 2 GB / 2 | 35 GB | 5 TB | **$35.99/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=953&aff=22782) |
| 4 GB KVM VPS | 4 GB / 3 | 60 GB | 7 TB | **$59.99/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=954&aff=22782) |
| 6 GB KVM VPS | 6 GB / 6 | 100 GB | 12 TB | **$89.99/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=955&aff=22782) |
| 8 GB KVM VPS | 8 GB / 7 | 150 GB | 20 TB | **$119.99/yr** —  [order](https://my.racknerd.com/cart.php?a=add&pid=956&aff=22782) |

Every plan on both lists includes a 1 Gbps port, one IPv4 address, full root access, SSD storage, the ctrl control panel and a choice of data center locations at checkout. Billing is annual, in USD, on both lists.

## Why the same amount of RAM has two prices

RackNerd sells these as distinct SKUs rather than one plan with a discount applied. The Black Friday SKUs were built around different spec points, which is why the 2 GB tier turns into 2.5 GB and why the 4 GB tier gains a core.

Compare them tier by tier:

- **1 GB:** identical specs, $6.01 cheaper on the promotional SKU.
- **2 GB vs 2.5 GB:** the cheaper one gives you half a gig more RAM for $8.01 less.
- **4 GB:** $47.98 buys 4 vCPU cores and 10 TB of transfer. The $59.99 plan gives you 3 cores and 7 TB. You pay $12.01 more for less hardware.
- **6 GB:** the promotional SKU saves $15.01 but drops the disk from 100 GB to 85 GB. This is the one tier where the standing plan has a real argument, and only if 85 GB is genuinely too tight.

The decision rule falls out of that: take the promotional SKU on every tier where it is in stock, and fall back to the standing plan only when you need 100 GB of disk on 6 GB of RAM or you need 8 GB, which the promotional batch does not offer.

👉 [Take the 4 GB plan at $47.98/year with 4 cores and 10 TB](https://my.racknerd.com/cart.php?a=add&pid=970&aff=22782)

## What renewal actually costs

RackNerd's FAQ answers this directly: "These RackNerd VPS specials are lifetime recurring. You can renew at the same rate for as long as you decide to keep the service." The promotional batch is described the same way, with annual pricing that renews at the same rate.

So the three-year cost of the cheapest plan is $47.94, against $65.97 for the standing 1 GB plan. On 4 GB it is $143.94 versus $179.97. There is no first-year discount that expires and no jump in year two. Whatever the checkout page shows is the number you should plan around.

## ctrl and the one-click apps: the part that decides your tier

Every plan ships with ctrl, RackNerd's own control panel. From it you can reboot, reinstall the OS, open an HTML5 VNC console, reset the root password, set inbound firewall rules, upgrade the plan, and install apps from a catalog of 13. That catalog currently includes AdminBolt (a cPanel/WHM replacement for hosting your own sites or reselling), OpenClaw, Hermes Agent, AnythingLLM, Ollama, LibreChat, n8n, Coolify, CyberPanel, CloudPanel and Docker with Portainer.

The catalog has memory floors, and RackNerd publishes them: **OpenClaw wants at least 8 GB of RAM. Hermes Agent, AnythingLLM, Ollama and LibreChat want at least 4 GB. n8n or Coolify are comfortable from 2 GB.**

Read that against the price tables and the trap is obvious. A 2.5 GB box at $27.98 will run n8n all day, and it will not run Ollama. Saving $20 by dropping from 4 GB to 2.5 GB costs you the entire reason you wanted the server. If a local model or an AI agent is the point of the purchase, the 4 GB SKU is the floor, not an upgrade.

Anything not in the catalog is still fair game. You get full root SSH access, so you can install whatever stack you want, and ctrl is there for power, reinstall and console work if you break it.

These are unmanaged KVM VPS. Nobody is going to patch your box or tune your stack for you. RackNerd's support runs 24/7 for platform issues, and the panel has an interactive demo you can click through without an account if you want to see the workflow first.

👉 [Pick the RAM tier that matches the app you plan to run](https://my.racknerd.com/aff.php?aff=22782)

## Should you wait for 12/12 or the Christmas sale?

RackNerd runs a sale around most holidays, and the Double 12 sale lands on December 12–13, with Christmas following on December 25–28 and a New Year sale on January 1–7. The historical floor is $14.99/year for a KVM plan, which turned up in a March Madness sale.

That puts the current $15.98 within about a dollar of the lowest price RackNerd has run. Waiting eight days for Double 12 buys you a shot at roughly a dollar, against the risk that the leftover Black Friday stock is gone by then. If you need a server this week, buy it this week. If you are idly curious and have nothing running, waiting costs you nothing.

## What to check before you pay

- **Location.** You pick the data center at checkout. Choose the one nearest your users, since latency is the one thing you cannot fix later with a plan upgrade.
- **Delivery.** Provisioning happens right after payment, so the box is online within minutes.
- **Operating system.** CentOS, Rocky Linux, AlmaLinux, Fedora, Debian and Ubuntu are all on the install list. Custom ISOs go through a support ticket. ctrl can reinstall or switch distributions later without a new order.
- **Growing later.** ctrl includes an upgrade path, so you can move up a tier instead of migrating to a new provider. Buy one size above your current load if you expect to grow within a few months, because the price gap between tiers is small.
- **Reputation, briefly.** Trustpilot shows 4.1 out of 5 across 371 reviews in a September 2026 snapshot. The individual reviews quoted around the web mention reverse DNS changes handled in about ten minutes, port 25 left unblocked, and one long-term customer reporting 100% uptime from their own monitoring. RackNerd also placed #3693 on the 2026 Inc. 5000.

## FAQ

**Does the renewal price go up after the first year?**
No. The specials are lifetime recurring, and you renew at the rate you signed up at for as long as you keep the service.

**Can I run Docker, WordPress or a mail server?**
Yes to all three. Docker with Portainer installs in one click from ctrl, WordPress runs on AdminBolt, CyberPanel or CloudPanel, or you can install it yourself over SSH. Root access means nothing is locked down.

**Can I change the OS after deployment?**
Yes. ctrl reinstalls the OS at any time and lets you switch distributions. The HTML5 VNC console covers recovery and installs from your own media.

**Will 1 GB be enough?**
For a single low-traffic site, a VPN endpoint, a Docker playground or n8n, yes. For anything with a database plus a web server plus a background worker running on the same box, 2.5 GB is the more comfortable starting point at $27.98.

**Is the 8 GB plan on sale too?**
Only on the standing list, at $119.99/year. The promotional batch tops out at 6 GB, so OpenClaw users pay the standard rate.

## The final rule

Small job, one service, minimal RAM: **1 GB at $15.98/year**. A couple of small apps or a busier site: **2.5 GB at $27.98/year**. Anything running a language model or an AI agent: **4 GB at $47.98/year**. OpenClaw, or a stack you know will grow: **8 GB at $119.99/year**.

Before you check out, confirm the price shown on the order page and select the data center closest to your users. Those are the two choices you cannot undo cheaply.

👉 [See which RackNerd specials are still in stock](https://my.racknerd.com/aff.php?aff=22782)
