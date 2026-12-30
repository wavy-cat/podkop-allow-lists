# podkop-allow-lists

Репозиторий с проблемными сервисами и подсетями в формате lst для [Podkop](https://github.com/itdoginfo/podkop).

На конец 2026 года оригинальный Podkop не поддерживает IPv6, для применения lst v6 списков используйте форк [podkopv6](https://github.com/wavy-cat/podkopv6) или [netshift](https://github.com/yandexru45/netshift).

## Домены

* Codecov: [lst](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/domains/codecov.lst)

## Подсети

* Scaleway: [lst v4](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/subnets/v4/scaleway.lst) | [lst v6](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/subnets/v6/scaleway.lst)
* Fastly: [lst v4](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/subnets/v4/fastly.lst) | [lst v6](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/subnets/v6/fastly.lst)
* Vercel: [lst v4](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/subnets/v4/vercel.lst) | [lst v6*](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/subnets/v6/vercel.lst)
* Railway: [lst v4](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/subnets/v4/railway.lst) | [lst v6*](https://raw.githubusercontent.com/wavy-cat/podkop-allow-lists/refs/heads/master/subnets/v6/railway.lst)

> [!NOTE]
> Подсети со звёздочкой на практике не используются сервисами, а потому использовать их нет никакого смысла.
