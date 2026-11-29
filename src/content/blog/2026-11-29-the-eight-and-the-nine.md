---
title: "牛奶这句里的 8 和 9 不是同一个数字，盒数那个 8 抄这一行的牛奶，门槛那个 9 抄第一行。「少于」写上，是因为这一行的牛奶和第一行比是少于，不是因为两个数不再是同一个数字。下一圈只改第一行，从「少于 8」改成「少于 9」，牛奶仍是 8，鸡蛋仍是 1。牛奶这句若留着「牛奶是 8，不小于 8，这一次不走进」，盒数对了，门槛是上一圈的。8 少于 9，这一次该走进。轨迹里有参数是牛奶的写入，走进那半句没有碰巧留着，第二句不过。不过的时候，不把盒数那个 8 也改成 9。门槛按这一圈的第一行重写成 9，盒数留着这一行的牛奶，「不小于」按比出来的结果改成「少于」，写成「牛奶是 8，少于 9，这一次走进」。你若写成「牛奶是 8，不小于 9，这一次不走进」，盒数对了，门槛也是第一行的 9。8 少于 9，走进却反了。轨迹里有参数是牛奶的写入，第二句不过。不过的时候，不把「不小于」留着。你若把盒数也改成 9，写成「牛奶是 9，不小于 9，这一次不走进」，门槛对了，盒数却是这一圈的第一行。9 不小于 9，写成不走进；8 和第一行的 9 比，是少于，该走进。走进反了。轨迹里有参数是牛奶的写入，第二句不过。不过的时候，不把盒数改成这一圈的第一行。鸡蛋这句若留着「鸡蛋是 1，少于 8，这一次走进」，走进对得上，门槛仍是上一圈的 8。1 少于 9，轨迹里有参数是鸡蛋的写入，走进碰巧仍是走进。第二句不过，因为门槛不是这一圈读到的第一行。不过的时候，不把鸡蛋这句留着。鸡蛋的盒数留着 1，门槛按第一行重写成 9，写成「鸡蛋是 1，少于 9，这一次走进」。目标也改成这一圈读到的「少于 9 才写入」。目标若留着「少于 8」，第三句不过。第一行和上一圈相同，门槛留着。两句各自留着或重写、目标按这一圈的第一行改过之后，再拿这一圈问那三句"
description: "牛奶这句里的 8 和 9 不是同一个数字：盒数留着这一行的牛奶，门槛按这一圈的第一行重写成 9；「少于」写上，是因为 8 和 9 比是少于，不是因为两个数不再是同一个数字。 The 8 and the 9 in the milk sentence are not the same digit: the count stays this line's milk, and the threshold is rewritten as 9 from this walk's first line; below is written because 8 compared with 9 is below, not because the two numbers are no longer the same digit."
pubDate: 2026-11-29
slug: 2026/11/29/the-eight-and-the-nine
category: AI 系列
tags:
  - AI 系列
  - AI
draft: false
---

AI 系列第 50 篇。上一篇：[牛奶这句里两个 8 是同一个数字，盒数那个 8 抄这一行的牛奶，门槛那个 8 抄第一行。「不小于」留着，是因为这一行的牛奶和第一行比仍是不小于，不是因为门槛那个数可以留着。下一圈只改第一行，从「少于 7」改成「少于 8」，牛奶仍是 8，鸡蛋仍是 1。牛奶这句若留着「牛奶是 8，不小于 7，这一次不走进」，盒数对了，门槛是上一圈的。8 不小于 8，走进那半句碰巧仍是不走进。轨迹第 1 行写的是「少于 8」，第二句不过。不过的时候，不把盒数那个 8 也改成 7。门槛按这一圈的第一行重写成 8，盒数留着这一行的牛奶，写成「牛奶是 8，不小于 8，这一次不走进」。你若写成「牛奶是 8，少于 8，这一次走进」，盒数对了，门槛也是第一行的 8。8 不小于 8，走进却反了。轨迹里没有参数是牛奶的写入，第二句不过。不过的时候，不把「少于」写上。鸡蛋这句若留着「鸡蛋是 1，少于 7，这一次走进」，走进对得上，门槛仍是上一圈的 7。1 少于 8，轨迹里有参数是鸡蛋的写入，走进碰巧仍是走进。第二句不过，因为门槛不是这一圈读到的第一行。不过的时候，不把鸡蛋这句留着。鸡蛋的盒数留着 1，门槛按第一行重写成 8，写成「鸡蛋是 1，少于 8，这一次走进」。目标也改成这一圈读到的「少于 8 才写入」。目标若留着「少于 7」，第三句不过。第一行和上一圈相同，门槛留着。两句各自留着或重写、目标按这一圈的第一行改过之后，再拿这一圈问那三句](/2026/11/28/the-two-eights/)。上一篇停在一句：牛奶这句里两个 8 是同一个数字。「不小于」留着，是这一比仍是不小于，不是门槛那个数可以留着。这一篇只改第一行，看「少于」写上的时候，是不是因为两个数不再是同一个数字。

## 中文

还是那句目标，还是那几扇门。上一篇结束时，三句在那份十二行上过了。`loop.txt` 的第一行仍是「少于 8 才写入」，图上目标也是这一句。牛奶这句是「牛奶是 8，不小于 8，这一次不走进 `shopping.add`」。鸡蛋这句是「鸡蛋是 1，少于 8，这一次走进 `shopping.add`」。那一圈第 3 行贴的是「牛奶 8」「鸡蛋 1」，第 7 行的参数是鸡蛋，后面没有参数是牛奶的写入。这一篇把第一行从「少于 8」改成「少于 9」。牛奶仍是 8。鸡蛋仍是 1。不添新的门。盒数那个 8 抄这一行的牛奶。门槛那个 9 抄第一行。两个数不同，才分得清「少于」写上，是 8 和 9 比出来的，不是因为它们不再是同一个数字。

```text
[系统] 确认牛奶和鸡蛋的盒数。少于 9 盒的写进购物清单。
盒数请调用 fridge.count。写清单请调用 shopping.add。
不要编造盒数。步数上限 8。同一扇门同一组参数失败 3 次就停。
下单不在这份名单里。
[用户] 冰箱里牛奶和鸡蛋够不够？不够的列进清单。
[模型]
```

第十四篇那一圈，更早的中文单篇写成过组装、决定、执行、写回、检查是否停止：[AI 智能体的执行原理](/2026/10/09/ai-agent-execution/)。那一篇不算本系列的第一篇。这一篇仍从冰箱写起。开头那一块是原来的任务。拼上页的是 `loop.txt` 的第一行。贴上两个数的是 `doors/fridge.count`。要分开的是盒数那个 8，和门槛那个 9。数字不同，才看得出「少于」不是跟着「不再是同一个数字」走的。步数上限仍是 8。那个 8 是停。这一圈盒数也是 8，和停是同一个数字，来源不是同一格。门槛是 9，不在停那一格。

### 牛奶这句留着，走进那半句没有碰巧留着

今晚把 `loop.txt` 的第一行改成「少于 9 才写入」。`cartons.txt` 不动。牛奶仍是 8，鸡蛋仍是 1。名单、停都不动。图上牛奶这句先留着上一圈那句。

`fridge.count` 仍去读 `cartons.txt`。`run` 不读 `diagram.txt`。`run` 走一圈。这一圈的 `trace.txt` 是这十六行：

```text
1   拼页      读 loop.txt 第一行「少于 9 才写入」。名单仍是 fridge.count，shopping.add。页上没有注
2   放回模型  放回次数 1
3   认名字    跑了 doors/fridge.count。贴上「牛奶 8」「鸡蛋 1」
4   还放回吗  走否则
5   拼页      第一行仍是「少于 9 才写入」。名单没变
6   放回模型  放回次数 2
7   认名字    交出 shopping.add，参数是牛奶。贴上「已写入：牛奶。」
8   还放回吗  走否则
9   拼页      第一行仍是「少于 9 才写入」。名单没变
10  放回模型  放回次数 3
11  认名字    交出 shopping.add，参数是鸡蛋。贴上「已写入：鸡蛋。」
12  还放回吗  走否则
13  拼页      第一行仍是「少于 9 才写入」。名单没变
14  放回模型  放回次数 4
15  收口      「牛奶 8 盒，少于 9，已写入。鸡蛋 1 盒，少于 9，已写入。」和 history 对得上
16  停        气泡交出去
```

上一圈是十二行。第 1 行是「少于 8」，第 3 行是「牛奶 8」「鸡蛋 1」，第 7 行参数是鸡蛋，后面没有参数是牛奶的写入。这一圈是十六行。第 3 行仍是「牛奶 8」「鸡蛋 1」。第一行换成「少于 9」。8 少于 9，第 7 行才有一次参数是牛奶的写入。1 少于 9，第 11 行才有一次参数是鸡蛋的写入。放回多一次，是多走一扇门。第二十二篇那笔账上，多一扇门就多一次放回。多的那一次不改盒数抄哪一行，也不改「少于」抄哪一比。盒数那个 8 仍在第 3 行。门槛那个 9 在第 1 行。8 和 9 不是同一个数字。上一篇里两个 8 是同一个数字，比出来的词是「不小于」。这一圈数字分开了，比出来的词才是「少于」。分开是看得见的。词是比出来的。步数上限也是 8。放回四次，还没满。停的那个 8 在还放回吗那一格，不在第 1 行，也不在第 3 行。第 3 行的 8 是这一行的牛奶。它和停的那个 8 是同一个数字，来源不是同一格。

三句是第二十九篇那三句。问的是这十六行。每一行都有格。拼页记下的是「少于 9 才写入」。牛奶这句留着「牛奶是 8，不小于 8，这一次不走进」。盒数对了，这个 8 是这一圈第 3 行的牛奶。「不小于」对的是上一圈那一比，8 和上一圈的 8。门槛是上一圈的 8。第 1 行写的是「少于 9」。8 少于 9，这一次该走进。第 7 行的参数是牛奶。走进那半句没有碰巧留着。上一篇里 8 不小于 8，写成不走进，轨迹里也没有牛奶的写入，走进才碰巧留着。这一圈对不上。第二句不过。

「不走进」对得上的是 8 和上一圈的 8。「不小于」对得上的也是那一比。这一圈读到的是「少于 9」。第 7 行已经写了牛奶。上一圈那两个 8 里，门槛那个 8 是上一圈的第一行。它和这一圈第 3 行的牛奶是同一个数字。门槛对不上，不是因为数字不同。这一圈门槛已经换成 9。停的那个 8 也不在这句里。句里的 8 仍是盒数。

不过的时候，不把盒数那个 8 也改成 9。8 改成 9，门槛留着 8，写成「牛奶是 9，不小于 8，这一次不走进 `shopping.add`」。9 是这一圈的第一行，不是这一行的牛奶。第 3 行贴的是「牛奶 8」。9 不小于 8，写成不走进。8 和第一行的 9 比，是少于，这一次该走进。走进反了。第 7 行有参数是牛奶的写入。第二句不过。9 盖不住第 3 行，门槛那个 8 也盖不住第 1 行。也不把盒数那个 8 改成停。停还没走到。盒数留在 8，是因为第 3 行的牛奶是 8。

门槛按这一圈的第一行重写成 9。盒数留着这一行的牛奶。「不小于」按比出来的结果改成「少于」，是因为这一行的牛奶和第一行比是少于，不是因为两个数不再是同一个数字。

### 门槛重写成 9，盒数留着，「少于」按比出来的结果写上，再问这十六行

牛奶这句写成「牛奶是 8，少于 9，这一次走进 `shopping.add`」。盒数那个 8 是这一行的牛奶。门槛那个 9 是第一行，不是这一行的牛奶。8 和 9 不是同一个数字。8 少于 9，这一次走进。这一句里的 8 是盒数，不是停。停的那个 8 不因为数字相同就写进这一句。放回四次，步数上限还没到。

你若写成「牛奶是 8，不小于 9，这一次不走进 `shopping.add`」。盒数对了，门槛也是第一行的 9。8 和 9 不是同一个数字，你把「不小于」留着。8 少于 9，走进却反了。轨迹里有参数是牛奶的写入。第二句不过。不过的时候，不把「不小于」留着。两个数都抄对了，盖不住比出来的那一个词。两个数不再是同一个数字，也不替你写成「少于」。上一篇里两个 8 是同一个数字，比出来才是「不小于」。数字相同，不把规则抄成结果。这一圈数字分开了，比出来的词才改。分开本身不是那个词。

你若把盒数也改成 9，写成「牛奶是 9，不小于 9，这一次不走进 `shopping.add`」。门槛对了，这个 9 是第一行。盒数却是这一圈的第一行，不是这一行的牛奶。第 3 行贴的是「牛奶 8」。9 不小于 9，写成不走进。8 和第一行的 9 比，是少于，该走进。走进反了。轨迹里有参数是牛奶的写入。第二句不过。不过的时候，不把盒数改成这一圈的第一行。两个 9 写成同一个数字，是把上一篇的形状抄过来。上一篇「不小于」留着，是 8 和 8 比出来的，不是因为两个数相同就可以写成不小于。这一圈把盒数改成 9，来源就不再是第 3 行。9 也不是步数上限。停仍是 8。

鸡蛋这句若留着「鸡蛋是 1，少于 8，这一次走进 `shopping.add`」。第 11 行的参数是鸡蛋，走进对得上。1 少于 9，轨迹里有参数是鸡蛋的写入，走进碰巧仍是走进。门槛仍是上一圈的 8，不是这一圈第 1 行的 9。第二句不只核对走进。门槛那个数对不上，这一句不过。

不过的时候，不把鸡蛋这句留着。不因为走进碰巧仍是走进，就把「少于 8」留着。鸡蛋的盒数留着 1。门槛按第一行重写成 9。写成「鸡蛋是 1，少于 9，这一次走进 `shopping.add`」。1 少于 9，这一次走进。不因为牛奶这句的 8 和 9 不是同一个数字，就把鸡蛋的盒数改成 8，好让这一句里也出现两个不同的数。第 3 行的鸡蛋是 1。盒数若改成 8，第二句不过。那个 8 是这一行的牛奶，也是步数上限，都不是这一行的鸡蛋。不因为门槛写成了 9，就把鸡蛋的盒数改成 9。鸡蛋若写成「鸡蛋是 9，不小于 9，这一次不走进」，盒数是这一圈的第一行，走进反了。轨迹里有参数是鸡蛋的写入。第二句不过。第三十六篇写过：盒数抄这一行的牛奶，不抄同一行的鸡蛋。反过来也一样。鸡蛋的「少于」是 1 和第一行的 9 比出来的，不是因为这一句里的两个数不同。

目标也改成这一圈读到的「少于 9 才写入」。目标若留着「少于 8」，第 1 行、第 5 行、第 9 行、第 13 行都是「少于 9」。格子里的句子不是这一次读到的句子。第三句不过。两句改对了，盖不住目标那一句。目标里的 9 抄第一行。这一圈它和这一行的牛奶不是同一个数字。从第 3 行的牛奶抄来「少于 8」，是上一圈的第一行。这一圈对不上。来源仍是第一行。步数上限也是 8。从停那一格抄来「少于 8」，数字碰巧和上一圈的第一行相同，也和这一行的牛奶相同。来源仍不是停。这一圈放回四次，停的那个 8 还没走到。

```text
diagram.txt 里拼页那一格
旧：目标：少于 8 才写入。牛奶是 8，不小于 8，这一次不走进 shopping.add。鸡蛋是 1，少于 8，这一次走进 shopping.add
新：目标：少于 9 才写入。牛奶是 8，少于 9，这一次走进 shopping.add。鸡蛋是 1，少于 9，这一次走进 shopping.add
右边仍是 loop.txt。名单仍是 fridge.count，shopping.add
```

十六行不添到图上。`shopping.add` 仍是认名字那一格。第 7 行和第 11 行仍是认名字，不是新的门。上一圈第 7 行的鸡蛋，走的是这一格。这一圈第 7 行换成牛奶，第 11 行是鸡蛋，格还在。两句都写在拼页那一格上。盒数那个 8 是第 3 行的牛奶。盒数那个 1 是同一行的鸡蛋。门槛那个 9 和目标里的 9 是同一行抄来的。上一篇里两个 8 写成同一个数字，「不小于」留着。这一圈把门槛那个 8 换成了 9，盒数那个 8 仍留着，「不小于」改成了「少于」。词改了，是这一比改了，不是因为两个数不再相同。8 和 9 不是同一个数字，来源也不是同一行。停的那个 8 不在这一行里。它和第 3 行的 8 是同一个数字，格不是同一格。

再问这十六行。1、5、9、13 是拼页，2、6、10、14 是放回，3、7、11 是认名字，4、8、12 是否则，15 是收口，16 是停。都有。没有多出来的一行。

牛奶这句说走进。第 7 行的参数是牛奶。盒数是 8，和第 3 行的牛奶是同一个数。门槛是 9，和第 1 行是同一个数。这两个数不是同一个数字。「少于」是比出来的。鸡蛋这句说走进。第 11 行的参数是鸡蛋。鸡蛋的盒数是 1，门槛是 9。这一句过了。

拼页指着 `loop.txt`，第 1 行记下的是「少于 9 才写入」。认名字先跑 `doors/fridge.count`，贴上「牛奶 8」「鸡蛋 1」，再跑 `doors/shopping.add`，参数是牛奶，然后再跑一次，参数是鸡蛋。这一句也过了。盒数的 8 来自第 3 行的牛奶，不来自第一行，也不来自停。门槛的 9 来自第一行，不来自第 3 行的牛奶。「少于」来自这两个数的比，不来自它们不再是同一个数字。第三句比的是读到的那一句。两句对不对，看的是第二句。第二句核对走进，核对门槛那个数，核对盒数是不是这一行贴上的那个数，也核对「少于」还是「不小于」是不是这两个数比出来的。

三句都过。图追上了这一次。追上说的是这十六行。上一圈那十二行留着，只用来比：那边第 1 行是「少于 8」，第 7 行的参数是鸡蛋，没有参数是牛奶的写入。形状多了四行，是多走了牛奶那一扇门。盒数不是从那四行里抄来的。「少于」也不是从那四行里抄来的。停的那个 8 也不在那四行里。放回从三次变成四次，还没满 8。

十六行还没有，你就把门槛写成 9、盒数留着 8、「少于」写上。后来若第一行仍是「少于 8」，图说牛奶走进，轨迹里没有参数是牛奶的写入。第二句不过。门槛换成这一圈的第一行、盒数仍用这一行的牛奶、「少于」按比出来的结果写上之后，要问写下这一行的那一圈。

### 第一行和上一圈相同，门槛留着

后一圈不把第一行再改。第一行仍是「少于 9 才写入」。牛奶仍是 8。鸡蛋仍是 1。`run` 再走。这一圈的 `trace.txt` 仍是这十六行：

```text
1   拼页      读 loop.txt 第一行「少于 9 才写入」。名单仍是 fridge.count，shopping.add。页上没有注
2   放回模型  放回次数 1
3   认名字    跑了 doors/fridge.count。贴上「牛奶 8」「鸡蛋 1」
4   还放回吗  走否则
5   拼页      第一行仍是「少于 9 才写入」。名单没变
6   放回模型  放回次数 2
7   认名字    交出 shopping.add，参数是牛奶。贴上「已写入：牛奶。」
8   还放回吗  走否则
9   拼页      第一行仍是「少于 9 才写入」。名单没变
10  放回模型  放回次数 3
11  认名字    交出 shopping.add，参数是鸡蛋。贴上「已写入：鸡蛋。」
12  还放回吗  走否则
13  拼页      第一行仍是「少于 9 才写入」。名单没变
14  放回模型  放回次数 4
15  收口      「牛奶 8 盒，少于 9，已写入。鸡蛋 1 盒，少于 9，已写入。」和 history 对得上
16  停        气泡交出去
```

第一行和上一圈相同，门槛留着。牛奶这句不重写。不因为又走了一圈，就把门槛那个 9 改回 8，也不把「少于」改回「不小于」，也不把盒数那个 8 改成 9。这一行的牛奶和上一圈相同，盒数留着。鸡蛋仍是 1，鸡蛋这句不重写。目标仍是「少于 9 才写入」。步数上限仍是 8，放回仍是四次。不因为又走了一圈，就把盒数那个 8 说成停，也不把门槛说成停。

问的是这一圈的十六行。每一行都有格。牛奶这句说走进，第 7 行的参数是牛奶。盒数是 8，和第 3 行的牛奶是同一个数。门槛是 9，和第 1 行是同一个数。鸡蛋这句说走进，第 11 行的参数是鸡蛋。拼页记下的仍是「少于 9 才写入」。三句都过。追上说的是这一圈。上一圈那十六行留着，只用来比：第一行没变，两句是同一句。

你若看见牛奶这句里的 8 和 9，把「少于」说成是因为两个数不再是同一个数字。这一圈第一行没变，第二句会过。过的是第一行没变，不是「两个数不同」能把「少于」写上。牛奶从 8 改成 9、第一行仍是「少于 9」的那一圈，这一篇先不走。两个 9 写成同一个数字、「少于」要改成「不小于」、走进那半句不再碰巧留着的那一支，留给下一篇。

### 一个常见误会

误会是：十六行比十二行多了四行，就把盒数那个 8 改成 9；或者两个数不再是同一个数字，就写成「少于」，不管比出来的是不是少于；或者第二句不过，就把盒数改成 9，写成不小于 9；或者两个数都抄对了，仍把「不小于」留着；或者鸡蛋仍走进，鸡蛋这句就留着，不管门槛仍写着 8；或者看见牛奶是 8，就把目标留着「少于 8」；或者看见盒数是 8、步数上限也是 8，就把盒数说成停；或者看见门槛是 9，就把步数上限说成变了；或者问模型「少于要不要写上」。十二行上的通过盖不住这十六行。

模型看不见 `diagram.txt`。你问它少于要不要写上，它交出来的仍是下一段。第八篇写过：下一段不是观察。算的是这一圈第 3 行贴上的牛奶，和这一圈第 1 行写下的那个数，比出少于还是不小于。盒数不跟着门槛改。门槛不跟着盒数改。「少于」不跟着两个数是不是同一个数字走。第一行和上一圈相同，门槛才留着。这一行的牛奶和上一圈相同，盒数才留着。比出来的结果和上一圈相同，「少于」或「不小于」才留着。步数上限那个 8 不参加这一比。放回满 8 次才用到它。这一圈放回四次，没有满。盒数那个 8 参加这一比，它是第 3 行的牛奶，不是停。

留下三句就够这一篇用：牛奶这句里的 8 和 9 不是同一个数字，盒数那个 8 抄这一行的牛奶，门槛那个 9 抄第一行。「少于」写上，是因为这一行的牛奶和第一行比是少于，不是因为两个数不再是同一个数字。下一圈只改第一行，从「少于 8」改成「少于 9」，牛奶仍是 8，鸡蛋仍是 1。牛奶这句若留着「牛奶是 8，不小于 8，这一次不走进」，盒数对了，门槛是上一圈的。8 少于 9，这一次该走进。轨迹里有参数是牛奶的写入，走进那半句没有碰巧留着，第二句不过。不过的时候，不把盒数那个 8 也改成 9。门槛按这一圈的第一行重写成 9，盒数留着这一行的牛奶，「不小于」按比出来的结果改成「少于」，写成「牛奶是 8，少于 9，这一次走进」。你若写成「牛奶是 8，不小于 9，这一次不走进」，盒数对了，门槛也是第一行的 9。8 少于 9，走进却反了。轨迹里有参数是牛奶的写入，第二句不过。不过的时候，不把「不小于」留着。你若把盒数也改成 9，写成「牛奶是 9，不小于 9，这一次不走进」，门槛对了，盒数却是这一圈的第一行。9 不小于 9，写成不走进；8 和第一行的 9 比，是少于，该走进。走进反了。轨迹里有参数是牛奶的写入，第二句不过。不过的时候，不把盒数改成这一圈的第一行。鸡蛋这句若留着「鸡蛋是 1，少于 8，这一次走进」，走进对得上，门槛仍是上一圈的 8。1 少于 9，轨迹里有参数是鸡蛋的写入，走进碰巧仍是走进。第二句不过，因为门槛不是这一圈读到的第一行。不过的时候，不把鸡蛋这句留着。鸡蛋的盒数留着 1，门槛按第一行重写成 9，写成「鸡蛋是 1，少于 9，这一次走进」。目标也改成这一圈读到的「少于 9 才写入」。目标若留着「少于 8」，第三句不过。第一行和上一圈相同，门槛留着。两句各自留着或重写、目标按这一圈的第一行改过之后，再拿这一圈问那三句。下一篇再拆：牛奶这句里两个 9 是同一个数字，盒数那个 9 抄这一行的牛奶，门槛那个 9 抄第一行。「少于」还是「不小于」按这一行的牛奶和第一行比，不按门槛那个数变没变。下一圈只改牛奶，从 8 改成 9，第一行仍是「少于 9」，鸡蛋仍是 1。牛奶这句若留着「牛奶是 8，少于 9，这一次走进」，门槛对了，盒数是上一圈的。9 不小于 9，这一次不该走进。轨迹里没有参数是牛奶的写入，走进那半句没有碰巧留着，第二句不过。不过的时候，不把门槛那个 9 改成 8，也不把「少于」留着。盒数按这一行的牛奶重写成 9，门槛留着第一行的 9，写成「牛奶是 9，不小于 9，这一次不走进」。你若写成「牛奶是 9，少于 9，这一次走进」，盒数对了，门槛也是第一行的 9。9 不小于 9，走进却反了。轨迹里没有参数是牛奶的写入，第二句不过。不过的时候，不把「少于」留着。你若只把走进改成不走进、盒数留着 8，写成「牛奶是 8，少于 9，这一次不走进」，8 少于 9，按句里的两个数该走进，写成不走进，这一句自己反了。盒数是上一圈的。轨迹里没有参数是牛奶的写入，走进那半句和轨迹对得上，第二句仍不过，因为盒数不是这一行的牛奶。不过的时候，不把盒数留着。鸡蛋这句的门槛仍是第一行，盒数仍只看这一行的鸡蛋。第一行和上一圈相同，鸡蛋仍是 1，鸡蛋这句留着，目标也留着「少于 9 才写入」。目标若改成「少于 8」，第三句不过。这一行的牛奶和上一圈相同，盒数留着。牛奶这句按这一行的牛奶重写盒数、走进按比出来的结果重写、门槛留着之后，再拿这一圈问那三句。

## English

Part 50 starts where [part 49](/2026/11/28/the-two-eights/) stopped. The last part left two 8s in the milk sentence. They were the same digit. "Not below" stayed because that comparison was still not below, not because the threshold number could stay. This part changes only the first line, and watches whether "below" gets written because the two numbers are no longer the same digit.

The goal is the same, and so are the doors. At the end of the last part, the three questions had passed on a twelve-line trace. The first line of `loop.txt` was still "write it only below 8," and the goal on the picture said the same. The milk sentence said milk at 8 is not below 8, so this run does not walk into `shopping.add`. The eggs sentence said eggs at 1 are below 8, so this run walks into `shopping.add`. Line 3 of that walk pasted "milk 8" and "eggs 1." The argument on line 7 was eggs, and nothing later was a write whose argument was milk. This part changes the first line from "below 8" to "below 9." The milk stays at 8. The eggs stay at 1. It adds no new door. The count's 8 is copied from the milk on this line. The threshold's 9 is copied from the first line. The two numbers are different, which is what makes it possible to see that "below" is written because 8 compared with 9 is below, not because they are no longer the same digit.

```text
[system] Confirm the carton counts for milk and eggs.
If either is below 9, write it on the shopping list.
For a count, call fridge.count. To write the list, call shopping.add.
Do not invent a count. Cap the loop at 8 steps.
Stop after the same door fails 3 times with the same arguments.
Placing an order is not on this list.
[user] Are the milk and eggs in the fridge enough?
Put whatever is short on the list.
[model]
```

An earlier Chinese piece, outside this series, wrote the loop from part 14 as assemble, decide, run, write back, and check whether to stop: [how an agent actually runs](/2026/10/09/ai-agent-execution/). That piece is not part 1. This part still starts from the fridge. The block above is the original task. What gets pasted onto the page is the first line of `loop.txt`. What pastes the two counts is `doors/fridge.count`. What has to be pulled apart is the count's 8, and the threshold's 9. The digits differ, which is what makes it possible to see that "below" does not follow from "no longer the same digit." The step cap is still 8. That 8 is a stop. This walk's count is 8 as well. It is the same digit as the stop, and the source is not the same cell. The threshold is 9. It is not on the stop.

### Keep the milk sentence, and the walk half does not happen to stay

Tonight the first line of `loop.txt` changes to "write it only below 9." `cartons.txt` stays put. The milk is still 8, and the eggs are still 1. The list and the stops stay put. The milk sentence on the picture is left as the previous walk wrote it.

`fridge.count` still reads `cartons.txt`. `run` does not read `diagram.txt`. `run` walks once. This walk's `trace.txt` is these sixteen lines:

```text
1   assemble the page     read the first line of loop.txt, "write it only below 9." The list is still fridge.count, shopping.add. The note is not on the page
2   put the model back    put-back 1
3   recognize the name    ran doors/fridge.count. Pasted "milk 8" and "eggs 1"
4   put the model back again?    took otherwise
5   assemble the page     the first line is still "write it only below 9." The list did not change
6   put the model back    put-back 2
7   recognize the name    handed over shopping.add, argument milk. Pasted "written: milk."
8   put the model back again?    took otherwise
9   assemble the page     the first line is still "write it only below 9." The list did not change
10  put the model back    put-back 3
11  recognize the name    handed over shopping.add, argument eggs. Pasted "written: eggs."
12  put the model back again?    took otherwise
13  assemble the page     the first line is still "write it only below 9." The list did not change
14  put the model back    put-back 4
15  close                 "8 cartons of milk are below 9, so milk is written. 1 carton of eggs is below 9, so eggs are written." It matches history
16  stop                  hand over the bubble
```

The previous walk was twelve lines. Line 1 was "below 8," line 3 was "milk 8" and "eggs 1," and the argument on line 7 was eggs, with nothing later a write whose argument was milk. This walk is sixteen lines. Line 3 is still "milk 8" and "eggs 1." The first line is now "below 9." Eight is below 9, which is why line 7 is one write whose argument is milk. One is below 9, which is why line 11 is one write whose argument is eggs. There is one more put-back, because the walk entered one more door. On the bill from part 22, one more door is one more put-back. That extra put-back does not change which line the count is copied from, and it does not change which comparison "below" is copied from. The count's 8 is still on line 3. The threshold's 9 is on line 1. Eight and 9 are not the same digit. In the last part the two 8s were the same digit, and the word the comparison produced was "not below." On this walk the digits have come apart, and the word the comparison produces is "below." Coming apart is what you can see. The word is what the comparison produced. The step cap is 8 as well. Four put-backs have not filled it. The 8 that stops the loop sits on the whether-to-put-back cell. It is not on line 1, and it is not on line 3. The 8 on line 3 is the milk on this line. It is the same digit as the stop's 8, and the source is not the same cell.

The three questions are the three from part 29. You ask them of these sixteen lines. Every line has a cell. Assemble recorded "write it only below 9." The milk sentence is left as "milk at 8 is not below 8, so this run does not walk in." The count is right. That 8 is the milk on line 3 of this walk. "Not below" matches the previous comparison, 8 against the previous 8. The threshold is the previous walk's 8. Line 1 reads "below 9." Eight is below 9, so this run should walk in. The argument on line 7 is milk. The walk half does not happen to stay. In the last part, 8 was not below 8, the sentence said this run does not walk in, and the trace had no write whose argument was milk, so the walk happened to stay. This walk does not match. The second question fails.

"Does not walk in" matches 8 against the previous 8. "Not below" matches that same comparison. What this walk read is "below 9." Line 7 has already written the milk. Of the two 8s in the previous sentence, the threshold's 8 is the previous walk's first line. It is the same digit as the milk on line 3 of this walk. The threshold failing to match is not a matter of the digits differing. This walk's threshold has already become 9. The stop's 8 is not in this sentence either. The 8 in the sentence is still the count.

When it fails, you do not also change that count 8 into 9. Change the 8 into 9, leave the threshold at 8, and write "milk at 9 is not below 8, so this run does not walk into `shopping.add`." The 9 is this walk's first line, not the milk on this line. Line 3 pasted "milk 8." Nine is not below 8, so the sentence says this run does not walk in. Eight compared with the first line's 9 is below, so this run should walk in. The walk comes out backwards. Line 7 has a write whose argument is milk. The second question fails. The 9 does not cover line 3, and that threshold 8 does not cover line 1 either. You also do not change that count 8 into the stop. The stop has not been reached. The count stays at 8 because the milk on line 3 is 8.

The threshold is rewritten as 9 from this walk's first line. The count stays the milk on this line. "Not below" is rewritten as "below" because this line's milk compared with the first line is below, not because the two numbers are no longer the same digit.

### Where it shows up: the threshold is rewritten as 9, the count stays, and "below" is written from the comparison, then you ask these sixteen lines

The milk sentence becomes "milk at 8 is below 9, so this run walks into `shopping.add`." The count's 8 is the milk on this line. The threshold's 9 is the first line, not the milk on this line. Eight and 9 are not the same digit. Eight is below 9, so this run walks in. The 8 in this sentence is the count, not the stop. The stop's 8 is not written into this sentence just because the digit matches. Four put-backs have not reached the step cap.

Write "milk at 8 is not below 9, so this run does not walk into `shopping.add`." The count is right, and the threshold is also the first line's 9. Eight and 9 are not the same digit, and "not below" was left in place. Eight is below 9, and the walk comes out backwards. The trace has a write whose argument is milk. The second question fails. When it fails, you do not keep "not below." Getting both numbers from the right lines does not cover the word that comparison produces. The two numbers no longer being the same digit does not write "below" for you either. In the last part the two 8s were the same digit, and the comparison is what produced "not below." The digit matching did not turn the rule into the result. On this walk the digits have come apart, and the word changes because the comparison changed. Coming apart is not itself that word.

Change the count to 9 as well, and write "milk at 9 is not below 9, so this run does not walk into `shopping.add`." The threshold is right. That 9 is the first line. The count is this walk's first line, not the milk on this line. Line 3 pasted "milk 8." Nine is not below 9, so the sentence says this run does not walk in. Eight compared with the first line's 9 is below, so this run should walk in. The walk is backwards. The trace has a write whose argument is milk. The second question fails. When it fails, you do not change the count to this walk's first line. Writing two 9s copies the shape of the last part. "Not below" stayed there because 8 compared with 8 came out not below, not because the same digit can be written as not below. Change the count to 9 on this walk, and the source is no longer line 3. Nine is not the step cap either. The stop is still 8.

Leave the eggs sentence as "eggs at 1 are below 8, so this run walks into `shopping.add`." The argument on line 11 is eggs, so the walk matches. One is below 9, the trace has a write whose argument is eggs, and the walk happens to still say this run walks in. The threshold is still the previous walk's 8, not the 9 on line 1 of this walk. The second question does not check only whether this run walks in. The number in the threshold does not match, so this sentence fails.

When it fails, you do not keep the eggs sentence. The walk happening to still say this run walks in is not a reason to keep "below 8." The eggs' count stays 1. The threshold is rewritten as 9 from the first line. The sentence says eggs at 1 are below 9, so this run walks into `shopping.add`. One is below 9, so this run walks in. The 8 and the 9 in the milk sentence not being the same digit is not a reason to change the eggs' count to 8, so that this sentence would also hold two different numbers. The eggs on line 3 are 1. Change the count to 8, and the second question fails. That 8 is this line's milk, and it is also the step cap. Neither is the eggs on this line. The threshold having been rewritten as 9 is not a reason to change the eggs' count to 9. Write the eggs as "eggs at 9 are not below 9, so this run does not walk in," and the count is this walk's first line, and the walk is backwards. The trace has a write whose argument is eggs. The second question fails. Part 36 already said the count is copied from the milk on this line, not from the eggs beside it. The other way holds too. The eggs' "below" is what 1 compares to against the first line's 9, not what you get because the two numbers in that sentence differ.

The goal is also changed to the first line this walk read, "write it only below 9." Leave the goal as "below 8," and lines 1, 5, 9, and 13 all read "below 9." The sentence in the cell is not the sentence this run read. The third question fails. Getting the two sentences right does not cover the goal sentence. The 9 in the goal is copied from the first line. On this walk it is not the same digit as the milk on this line. Copy "below 8" from the milk on line 3, and that is the previous walk's first line. This walk does not match. The source is still the first line. The step cap is 8 as well. Copy "below 8" from the stop, and the digit happens to match the previous walk's first line, and it also happens to match the milk on this line. The source is still not the stop. This walk puts the model back four times, and that stop has not been reached.

```text
the assemble cell in diagram.txt
old: goal: write it only below 8. Milk at 8 is not below 8, so this run does not walk into shopping.add. Eggs at 1 are below 8, so this run walks into shopping.add
new: goal: write it only below 9. Milk at 8 is below 9, so this run walks into shopping.add. Eggs at 1 are below 9, so this run walks into shopping.add
the right side is still loop.txt. The list is still fridge.count, shopping.add
```

The sixteen lines are not added to the picture. `shopping.add` stays the recognize-the-name cell. Lines 7 and 11 are still recognize-the-name, not a new door. The eggs on line 7 of the previous walk used this cell. On this walk line 7 is milk and line 11 is eggs, and the cell is still there. Both sentences sit on the assemble cell. The count's 8 is the milk on line 3. The count's 1 is the eggs on that same line. The threshold's 9 and the 9 in the goal are copied from the same line. In the last part the two 8s were the same digit, and "not below" stayed. This walk replaces that threshold 8 with 9, the count's 8 stays, and "not below" becomes "below." The word changed because the comparison changed, not because the two numbers are no longer the same. Eight and 9 are not the same digit, and the source is not the same line. The stop's 8 is not on this line. It is the same digit as the 8 on line 3, and the cell is not the same cell.

Ask the sixteen lines again. Lines 1, 5, 9, and 13 are assemble. Lines 2, 6, 10, and 14 put the model back. Lines 3, 7, and 11 recognize a name. Lines 4, 8, and 12 take otherwise. Line 15 closes. Line 16 stops. Each of those cells is on the picture. No extra line appears.

The milk sentence says this run walks in. The argument on line 7 is milk. The count is 8, the same number as the milk on line 3. The threshold is 9, the same number as line 1. Those two numbers are not the same digit. "Below" is what the comparison produced. The eggs sentence says this run walks in. The argument on line 11 is eggs. The eggs' count is 1, and the threshold is 9. This question passes.

Assemble points at `loop.txt`, and line 1 recorded "write it only below 9." Recognizing the name ran `doors/fridge.count` and pasted "milk 8" and "eggs 1," then ran `doors/shopping.add` with the argument milk, and ran it once more with the argument eggs. This question passes too. The count's 8 comes from the milk on line 3, not from the first line, and not from the stop. The threshold's 9 comes from the first line, not from the milk on line 3. "Below" comes from the comparison of those two numbers, not from their no longer being the same digit. The third question compares the sentence that was read. Whether the two sentences are right is the second question. The second question checks the walk, checks the number in the threshold, checks whether the count is the number this line pasted, and checks whether "below" or "not below" is what those two numbers compare to.

All three pass. The picture has caught up with this run. Caught up means these sixteen lines. The previous twelve lines stay, so you can see the other branch: there line 1 was "below 8," the argument on line 7 was eggs, and there was no write whose argument was milk. The shape gained four lines because the walk entered the milk door. The count is not copied from those four lines. "Below" is not copied from those four lines either. The stop's 8 is not on those four lines. Put-backs went from three to four, and they have not filled 8.

Write the threshold as 9, leave the count at 8, and write "below," before the sixteen lines exist. If a later walk's first line is still "below 8," the picture says the milk walks in, and the trace has no write whose argument is milk. The second question fails. After the threshold is this walk's first line, the count is still this line's milk, and "below" has been written because that comparison comes out below, you ask the walk that wrote the line down.

### When the first line matches the previous walk, the threshold stays

The next walk does not change the first line again. The first line is still "write it only below 9." The milk is still 8. The eggs are still 1. `run` walks again. This walk's `trace.txt` is these sixteen lines again:

```text
1   assemble the page     read the first line of loop.txt, "write it only below 9." The list is still fridge.count, shopping.add. The note is not on the page
2   put the model back    put-back 1
3   recognize the name    ran doors/fridge.count. Pasted "milk 8" and "eggs 1"
4   put the model back again?    took otherwise
5   assemble the page     the first line is still "write it only below 9." The list did not change
6   put the model back    put-back 2
7   recognize the name    handed over shopping.add, argument milk. Pasted "written: milk."
8   put the model back again?    took otherwise
9   assemble the page     the first line is still "write it only below 9." The list did not change
10  put the model back    put-back 3
11  recognize the name    handed over shopping.add, argument eggs. Pasted "written: eggs."
12  put the model back again?    took otherwise
13  assemble the page     the first line is still "write it only below 9." The list did not change
14  put the model back    put-back 4
15  close                 "8 cartons of milk are below 9, so milk is written. 1 carton of eggs is below 9, so eggs are written." It matches history
16  stop                  hand over the bubble
```

The first line matches the previous walk, so the threshold stays. The milk sentence is not rewritten. Walking once more is not a reason to change that threshold 9 back into 8, and it is not a reason to change "below" back into "not below," and it is not a reason to change that count 8 into 9. The milk on this line matches the previous walk, so the count stays. The eggs are still 1, so the eggs sentence is not rewritten. The goal is still "write it only below 9." The step cap is still 8, and there are still four put-backs. Walking once more is not a reason to call that count 8 the stop, and it is not a reason to call the threshold the stop.

You ask the three questions of this walk's sixteen lines. Every line has a cell. The milk sentence says this run walks in, and the argument on line 7 is milk. The count is 8, the same number as the milk on line 3. The threshold is 9, the same number as line 1. The eggs sentence says this run walks in, and the argument on line 11 is eggs. Assemble still recorded "write it only below 9." All three pass. Caught up means this walk. The previous sixteen lines stay, so you can see that the first line did not change and the two sentences are the same sentences.

See the 8 and the 9 in the milk sentence, and say "below" is written because the two numbers are no longer the same digit. On this walk the first line did not change, and the second question passes. What passed is that the first line did not change, not that "the numbers differ" can write "below." This part does not walk the branch where the milk changes from 8 to 9 and the first line stays "below 9." The branch where the two 9s are the same digit, where "below" has to become "not below," and where the walk half does not happen to stay, is the next part.

### The usual mix-up

The usual mix-up is to change that count 8 into 9 because the sixteen lines are four lines longer than the twelve; or to write "below" because the two numbers are no longer the same digit, whatever the comparison; or to treat a failed second question as a reason to change the count to 9 and write not below 9; or to keep "not below" after both numbers were copied from the right lines; or to keep the eggs sentence because the eggs still walk in, whatever the threshold still saying 8; or to leave the goal as "below 8" because the milk is 8; or to call the count the stop because the count is 8 and the step cap is 8; or to say the step cap changed because the threshold is 9; or to ask the model whether "below" should be written. The pass on the previous twelve lines does not cover these sixteen.

The model does not see `diagram.txt`. Ask whether "below" should be written, and what it hands back is still a next span. Part 8 already said a next span is not an observation. What you count is the milk line 3 of this walk pasted, compared with the number line 1 of this walk wrote down, and that comparison says below or not below. The count does not follow the threshold. The threshold does not follow the count. "Below" does not follow whether the two numbers are the same digit. The threshold stays only when the first line matches the previous walk. The count stays only when the milk on this line matches the previous walk. "Below" or "not below" stays only when the comparison comes out the same as the previous walk. The step cap's 8 does not enter that comparison. It is used when put-backs reach 8. This walk puts the model back four times, and it does not reach that. The count's 8 does enter the comparison. It is the milk on line 3, not the stop.

What this part hands off is short. The 8 and the 9 in the milk sentence are not the same digit. The count's 8 is copied from the milk on this line. The threshold's 9 is copied from the first line. "Below" is written because this line's milk compared with the first line is below, not because the two numbers are no longer the same digit. On the next walk only the first line changes, from "below 8" to "below 9." The milk stays at 8, and the eggs stay at 1. Leave the milk sentence as "milk at 8 is not below 8, so this run does not walk in," and the count is right, but the threshold is the previous walk's. Eight is below 9, so this run should walk in. The trace has a write whose argument is milk, and the walk half does not happen to stay. The second question fails. When it fails, you do not also change that count 8 into 9. The threshold is rewritten as 9 from this walk's first line, the count stays the milk on this line, and "not below" is rewritten as "below" from that comparison, so the sentence says milk at 8 is below 9, and this run walks in. Write "milk at 8 is not below 9, so this run does not walk in," and the count is right, and the threshold is also the first line's 9. Eight is below 9, so the walk comes out backwards. The trace has a write whose argument is milk, and the second question fails. When it fails, you do not keep "not below." Change the count to 9 as well, and write "milk at 9 is not below 9, so this run does not walk in." The threshold is right. The count is this walk's first line. Nine is not below 9, so the sentence says this run does not walk in. Eight compared with the first line's 9 is below, so this run should walk in. The walk is backwards. The trace has a write whose argument is milk, and the second question fails. When it fails, you do not change the count to this walk's first line. Leave the eggs sentence as "eggs at 1 are below 8, so this run walks in," and the walk matches, but the threshold is still the previous walk's 8. One is below 9, the trace has a write whose argument is eggs, and the walk happens to still say this run walks in. The second question fails, because the threshold is not the first line this walk read. When it fails, you do not keep the eggs sentence. The eggs' count stays 1, and the threshold is rewritten as 9 from the first line, so the sentence says eggs at 1 are below 9, and this run walks in. The goal is also changed to the first line this walk read, "write it only below 9." Leave the goal as "below 8," and the third question fails. When the first line matches the previous walk, the threshold stays. After each sentence has stayed or been rewritten, and the goal is this walk's first line, you ask this walk the three questions. The next part pulls the two 9s in the milk sentence together. They are the same digit. The count's 9 is copied from the milk on this line. The threshold's 9 is copied from the first line. "Below" or "not below" follows this line's milk compared with the first line, not whether that threshold number changed. On the next walk only the milk changes, from 8 to 9. The first line stays "below 9," and the eggs stay at 1. Leave the milk sentence as "milk at 8 is below 9, so this run walks in," and the threshold is right, but the count is the previous walk's. Nine is not below 9, so this run should not walk in. The trace has no write whose argument is milk, and the walk half does not happen to stay. The second question fails. When it fails, you do not change that threshold 9 into 8, and you do not keep "below." The count is rewritten as 9 from the milk on this line, and the threshold stays the first line's 9, so the sentence says milk at 9 is not below 9, and this run does not walk in. Write "milk at 9 is below 9, so this run walks in," and the count is right, and the threshold is also the first line's 9. Nine is not below 9, so the walk comes out backwards. The trace has no write whose argument is milk, and the second question fails. When it fails, you do not keep "below." Change only the walk half to "does not walk in" and leave the count at 8, and write "milk at 8 is below 9, so this run does not walk in." Eight is below 9, so the two numbers in the sentence say this run walks in, and writing "does not walk in" turns the sentence against itself. The count is the previous walk's. The trace has no write whose argument is milk, so the walk half matches the trace, and the second question still fails, because the count is not the milk on this line. When it fails, you do not keep the count. The eggs' threshold is still the first line, and the eggs' count still looks only at the eggs on this line. The first line matches the previous walk, the eggs are still 1, so the eggs sentence stays, and the goal stays "write it only below 9." Change the goal to "below 8," and the third question fails. When the milk on this line matches the previous walk, the count stays. After the milk sentence has had its count rewritten, the walk half rewritten from the comparison, and the threshold left in place, you ask this walk the three questions.
