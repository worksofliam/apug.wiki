Before and after examples of apug to HTML.

```
a(href='google.com') Google
```

```
<a href="google.com">Google</a>
```

---

```
p My item list
ul
  li Item
  li Item
  li Item
```

```
<p>My item list</p>
<ul>
   <li>Item</li>
   <li>Item</li>
   <li>Item</li>
</ul>
```

---

```
//- will not output within markup
p foo
p bar
```

```
<p>foo</p><p>bar</p>
```

---

```
pre
  |How
  | are you?
```

```
<pre>How are you?</pre>
```

---

```
table(style='width:100%')
  tbody
    tr
      th Firstname
      th Lastname
      th Age
    tr
      td Jill
      td Smith
      td 50
    tr
      td Eve
      td Jackson
      td 94
```

```
<table style="width:100%">
   <tbody>
      <tr>
         <th>Firstname</th>
         <th>Lastname</th>
         <th>Age</th>
      </tr>
      <tr>
         <td>Jill</td>
         <td>Smith</td>
         <td>50</td>
      </tr>
      <tr>
         <td>Eve</td>
         <td>Jackson</td>
         <td>94</td>
      </tr>
   </tbody>
</table>
```

---

```
Dcl-S JobUser Char(10) Inz(*USER);

APUG_Init();
APUG_AddVar('user':%Trim(JobUser));
Ptr = APUG('./pug/test.pug');
```

```
title Test page
h2 Current job user
p=user
```

```
<title>Test page</title>
<h2>Current job user</h2>
<p>LIAM</p>
```

```
title Test page
h2 Current job user
p
  |You are user&nbsp;
  |=user
  |.
```

```
<title>Test page</title>
<h2>Current job user</h2>
<p>You are user&nbsp;LIAM.</p>
```

---

```
.myclass
  p Hello world
```

```
<div class="myclass">
  <p>Hello world</p>
</div>
```

---

```
#myid
  p Hello world
```

```
<div id="myid">
  <p>Hello world</p>
</div>
```